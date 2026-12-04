<!--
SPDX-License-Identifier: Apache-2.0
SPDX-FileCopyrightText: 2025 The Linux Foundation
-->

# 🏷️ Check Calendar Versioning String/Tag

> [!WARNING]
> Deprecated: this action gets no further changes or releases.
> [`lfreleng-actions/tag-validate-action`](https://github.com/lfreleng-actions/tag-validate-action)
> replaces it; see
> [Migrating to tag-validate-action](#migrating-to-tag-validate-action).
> The maintainers will archive this repository. References to its existing
> tags and commits keep working after that.

Validates a given string for conformity to Calendar Versioning.

Refer to the site/documentation: [Calendar Versioning](https://calver.org/)

## tag-validate-calver-action

## Usage Example

Pass the string to check as input to the action:

<!-- markdownlint-disable MD013 -->

```yaml
steps:
  - name: "Check string for: CalVer"
    if: startsWith(github.ref, 'refs/tags/')
    uses: lfreleng-actions/tag-validate-calver-action@51d2c429661b8040db2f4cc85a69184c5f64b297 # v0.1.3
    with:
      string: ${{ github.ref_name }}
```

<!-- markdownlint-enable MD013 -->

## Inputs

<!-- markdownlint-disable MD013 -->

| Name         | Required | Default   | Description                                        |
| ------------ | -------- | --------- | -------------------------------------------------- |
| string       | True     | N/A       | Tag/version string to check for conformity         |
| exit_on_fail | False    | false     | Exits/aborts with error if check fails             |

<!-- markdownlint-enable MD013 -->

## Outputs

<!-- markdownlint-disable MD013 -->

| Name        | Description                                                |
| ----------- | ---------------------------------------------------------- |
| valid       | Set true when tag/string conforms to Calendar Versioning   |
| dev_version | Set true when tag contains pre-release/development strings |

<!-- markdownlint-enable MD013 -->

## Migrating to tag-validate-action

Replace the step from the usage example above with a call to
[`lfreleng-actions/tag-validate-action`](https://github.com/lfreleng-actions/tag-validate-action),
pinned to the commit SHA of its latest release:

<!-- markdownlint-disable MD013 -->

```yaml
steps:
  - name: "Check string for: CalVer"
    if: startsWith(github.ref, 'refs/tags/')
    uses: lfreleng-actions/tag-validate-action@0000000000000000000000000000000000000000  # REPLACE: vX.Y.Z
    with:
      tag_string: ${{ github.ref_name }}
      require_type: 'calver'
```

<!-- markdownlint-enable MD013 -->

### Input mapping

<!-- markdownlint-disable MD013 -->

| This action                           | tag-validate-action                                           |
| ------------------------------------- | ------------------------------------------------------------- |
| `string`                              | `tag_string`                                                  |
| `exit_on_fail: 'true'`                | `require_type: 'calver'`: a non-CalVer tag fails the step     |
| `exit_on_fail: 'false'` (the default) | Nothing matches it; see the differences below                 |

<!-- markdownlint-enable MD013 -->

### Output mapping

<!-- markdownlint-disable MD013 -->

| This action   | tag-validate-action                                                         |
| ------------- | --------------------------------------------------------------------------- |
| `valid`       | `valid` with `require_type: 'calver'`, or `tag_type` of `calver` or `both`  |
| `dev_version` | `development_tag`                                                           |

<!-- markdownlint-enable MD013 -->

### Differences

Check your own tags against these before you move:

1. **It accepts fewer CalVer forms.** Release v1.2.0 of `tag-validate-action`
   needs a four digit year, three segments, a month from 1 to 12, and a `-`
   before any modifier. This action accepts `24.04` and `25.02.3` (two digit
   years), `2025.02` (two segments), and `2025.02.3_post1` and
   `2025.02.3.post1` (`_` and `.` modifiers); the replacement classifies each
   of them as `other`. It classifies `2025.13.1`, which passes here, as
   `semver`.
   [lfreleng-actions/tag-validate-action#487](https://github.com/lfreleng-actions/tag-validate-action/issues/487)
   tracks support for these forms.
2. **A failed check fails the step.** This action sets `valid` to `false` and
   carries on unless `exit_on_fail` is `'true'`. The replacement fails the
   step when the tag does not meet `require_type`. To carry on instead,
   either set `continue-on-error: true` on the step and read `valid`, or omit
   `require_type` and test whether `tag_type` is `calver` or `both`. Without
   `require_type`, `valid` is `true` for any format.
3. **It uploads a JSON artifact by default.** It uploads its result as a
   JSON artifact (`upload_json`, default `true`). With `tag_string`, release
   v1.2.0 reads `tag_type` and `development_tag` from that same JSON, so
   setting `upload_json` to `false` leaves `tag_type` as `unknown` and
   `development_tag` as `false`. Keep it `true` if you read either output.
   Its job summary (`github_step_summary`) covers tags it checks in a
   repository, not a `tag_string`, so it writes none for this step.
4. **It weighs more.** Each run sets up Python and uv, then installs the
   validator from the action's own source at the pinned commit, with the
   dependencies its `uv.lock` pins. This action runs a single bash step.
5. **It rejects an uppercase `V` prefix.** This action accepts
   `V2025.02.3`; `tag-validate-action` v1.2.0 and earlier classify it as
   `other`.
   [lfreleng-actions/tag-validate-action#486](https://github.com/lfreleng-actions/tag-validate-action/issues/486)
   fixes that.
6. **Development markers differ.** `development_tag` uses the replacement's
   own list of markers, which also includes `test`.

The replacement can also check tag signatures, signing key ownership, the
branch, tag age and version increments; its
[README](https://github.com/lfreleng-actions/tag-validate-action#readme)
documents those inputs.

## Implementation Details

There is no single fixed/agreed standard for calendar versioning, so this
action performs a simple regular expression test that a variety of different
calendar versioning implementations should pass.

The action removes a single leading `v` or `V` before the check, then
accepts strings with these parts, in order:

- a 2 or 4 digit year (`YY` or `YYYY`)
- a `.` followed by a 1 or 2 digit second segment (e.g. `MM` or `0M`)
- optionally, a `.` followed by a numeric micro segment
- optionally, one or more alphanumeric modifiers, each preceded by `.`, `-`
  or `_`

Examples that pass: `24.04`, `25.02.3`, `2025.02`, `2025.2.3`,
`2025.02.3-dev1`, `25.02.3-rc.1`, `2025.02.3_post1`

Examples that fail: `1.2.3`, `20250.3.4`, `2025x02.3.0`, `2025.02.3.`,
`2025.02-`

The check does not verify that the second segment is a valid month.

The RegEx used for calendar versioning compliance is:

`pattern="^(\d{2}|\d{4})\.(\d{1,2})(\.\d+)?([.\-_][0-9A-Za-z]+)*$"`

The RegEx used for development compliance is:

`pattern="(dev|pre|alpha|beta|rc|snapshot|nightly|canary|preview)"`

For further details: <https://regex101.com/r/d6KWNO/1>

The second RegEx uses the grep flags `"-Eqi"` which makes the match
case-insensitive and allows for partial matches.
