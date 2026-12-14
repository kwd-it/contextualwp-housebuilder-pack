# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

### Changed

- **Tested up to WordPress 7.2.** The plugin header's `Tested up to` moves from 6.8 to **7.2** after a regression pass on a disposable, non-client WordPress 7.2 site (PHP 8.3, MySQL 5.7, ACF 6.8.13, ContextualWP 1.3.8) with synthetic fixtures: activation and admin notices with core active and inactive, the three bootstrap cases, the baseline versus with-pack export comparison, and the plots feed (fields, completeness signals, permissions, pagination) ingested by Contextual Console. The minimum WordPress version (6.4), PHP version (8.3) and minimum core version (1.3.3) are unchanged, and no runtime code changed.

## 0.4.9 - 2026-11-26

### Fixed

- **`GET /wp-json/contextualwp-housebuilder/v1/plots`**: **stable pagination**. Results are now ordered by modification date and then post ID (both descending). Previously plots sharing a modification time (common after a bulk import or sync) could be ordered differently on each page, so clients paging through the feed saw some plots twice and missed others. Fields, page size limits and permissions are unchanged; the order differs only among plots with identical modification times.

### Changed

- Minimum supported PHP version raised from 8.1 to **8.3** (plugin header `Requires PHP`, `composer.json`, README). PHP 8.1 reached end of life on 2025-12-31. No runtime behaviour, status enum or default changed.
- Two development titles in `PlotDatasetMapperCompletenessTest` were replaced with neutral example values, per the fixture policy in `DEVNOTES.md`. Test behaviour and assertions are unchanged.

## 0.4.8 - 2026-06-25

### Fixed

- **`GET /wp-json/contextualwp-housebuilder/v1/plots`**: **detection accuracy** for asset completeness signals. Several valid stored shapes were previously reported as **`missing`** even though the asset existed. This release recognises those shapes; it does **not** change the **`present`** / **`missing`** / **`unknown`** status enum, requirement-default semantics, or linked development resolution.
- **Development intro video**: a video-labelled field now treats **any present value** as a video reference, instead of only recognising selected provider URLs. Intro videos stored as **bare IDs**, **self-hosted file URLs**, **embed** or **oEmbed** values, **attachment IDs**, or **nested ACF arrays** are now recognised as **`present`**.
- **Development intro image**: intro image values stored as a **URL**, **attachment ID**, **`src`** key, or **ACF image array** are now recognised as **`present`**.
- **Plot floor plans**: floor plans stored in **`acf/plot-floorplans`** Gutenberg block data within **`post_content`** are now recognised as **`present`**. Flattened ACF repeater keys (for example **`floors_0_floorplan`**) are treated as present when a non-empty value exists. Existing **post-meta-based** floor plan detection is preserved and continues to work.

### Added

- Generic default meta key candidates for development **`intro_video`** and **`intro_image`** were broadened (still overridable via **`contextualwp_housebuilder_development_meta_key_candidates`**).
- Filters for block-stored floor plan detection: **`contextualwp_housebuilder_floor_plan_block_names`** (default **`acf/plot-floorplans`**) and **`contextualwp_housebuilder_floor_plan_block_field_pattern`** (default matches flattened **`floors_{index}_floorplan`** repeater keys).
- PHPUnit coverage for intro media value shapes, intro image value shapes, and block-stored floor plan detection (extended `PlotDatasetMapperCompletenessTest`, new `AssetPresenceHelperTest`).

### Notes

- This is a **detection accuracy fix only**. No new product features, no status enum changes, and no requirement-default changes. No site-specific identifiers (post, plot, development, or attachment IDs) or one-off values are hardcoded.

## 0.4.7 - 2026-06-23

### Changed

- **`GET /wp-json/contextualwp-housebuilder/v1/plots`**: **default required-asset rules** for completeness signals introduced in 0.4.6. The endpoint can now emit actionable **`missing`** statuses in common real-world cases instead of staying on **`unknown`** when requirement was previously undetermined.
- **Plot floor plans**: marketing-ready plot statuses (for example **`available`**, **`released`**, **`for sale`**, **`on market`**, **`coming soon`**) default to **`floor_plan_required: true`** when floor-plan meta key candidates are configured and presence is detectable. Non-marketing statuses (for example **`sold`**, **`reserved`**, **`under offer`**, **`exchanged`**, **`completed`**, **`unavailable`**) default to **`floor_plan_required: false`**. Unrecognised or missing plot status remains non-actionable (**`null`** requirement).
- **Development intro media**: **published** linked developments default to requiring intro media when intro video/image meta key candidates are configured and presence was checked. Non-published linked developments (draft, private, pending, etc.) remain non-actionable by default.
- Completeness statuses remain **`present`**, **`missing`**, or **`unknown`** only. **`unknown`** is intentionally non-actionable and covers both undetermined requirements and explicitly not-required assets.
- Existing filters still override defaults: **`contextualwp_housebuilder_plot_floor_plan_required`**, **`contextualwp_housebuilder_development_intro_media_required`**, **`contextualwp_housebuilder_plot_completeness_signals`**, **`contextualwp_housebuilder_development_completeness_signals`**.

### Added

- PHPUnit coverage for default required-asset rules (`CompletenessSignalsTest`, extended `PlotDatasetMapperCompletenessTest`).

### Notes

- Intended to work with **Contextual Console v1.2.0**, which ingests these fields and can raise warnings when the plots endpoint returns actionable **`missing`** statuses.
- Whether a given site produces warnings still depends on real source data, configured meta key candidates, inheritance or fallback behaviour, and any project-specific filters. This release improves conservative defaults; it does not guarantee warnings on every site.

## 0.4.6 - 2026-06-22

### Added

- **`GET /wp-json/contextualwp-housebuilder/v1/plots`**: additive **asset completeness signals** for downstream monitoring (for example Contextual Console). Plot rows now include **`has_floor_plan`**, **`floor_plan_required`**, and **`floor_plan_completeness_status`**. When a plot links to a development post, rows also include **`has_intro_video`**, **`has_intro_image`**, **`intro_media_type`**, and **`intro_media_completeness_status`** (derived from the linked development's meta). Status values are **`present`**, **`missing`**, or **`unknown`** only; the pack does not raise issues or enforce editor validation.
- Filters for project-specific required-asset rules: **`contextualwp_housebuilder_plot_floor_plan_required`**, **`contextualwp_housebuilder_development_intro_media_required`**, **`contextualwp_housebuilder_plot_completeness_signals`**, **`contextualwp_housebuilder_development_completeness_signals`**.
- Filter **`contextualwp_housebuilder_development_meta_key_candidates`**: ordered post meta key lists for development intro media fields (mirrors the plot meta key candidate pattern).
- Default meta key candidates for **`floor_plan`** on plots and **`intro_video`** / **`intro_image`** on linked developments; extend via existing **`contextualwp_housebuilder_plot_meta_key_candidates`** and the new development filter.
- PHPUnit coverage for completeness signal mapping (`PlotDatasetMapperCompletenessTest`).

## 0.4.5 - 2026-05-17

### Fixed

- **`GET /wp-json/contextualwp-housebuilder/v1/plots`**: authenticated plot dataset mapping now returns the assigned linked **development** post title when that development is **draft** or otherwise not published (for example pipeline monitoring where the plot is live but the parent development is still unpublished). Response shape unchanged; only the linked post **title** is exposed (not draft body, excerpts, or custom fields). **`house_type`** linked titles remain **publish-only**. Linked development titles for **trash** or **auto-draft** posts are still omitted.

### Added

- PHPUnit coverage for development label resolution (`PlotDatasetMapperDevelopmentTest`).

## 0.4.4 - 2026-05-16

### Added

- **`GET /wp-json/contextualwp-housebuilder/v1/plots`**: each plot row now includes **`last_modified_by`**: a safe display label (WordPress `display_name` only) for the user who last modified the plot; **`null`** when no safe label is available. Does not expose user IDs, logins, email, roles, capabilities, or profile data.

### Changed

- Minimum **ContextualWP core** version for this pack: **1.3.3** (required for the safe modified-author helper).

## 0.4.3 - 2026-05-06

### Fixed

- **`GET /wp-json/contextualwp-housebuilder/v1/plots`**: plot **`status`** now resolves legacy meta values more reliably (ordered meta key candidates are walked until a value normalises; two-item `[value, label]` choice lists are supported). Response shape unchanged.

## 0.4.2 - 2026-05-06

### Fixed

- **`GET /wp-json/contextualwp-housebuilder/v1/plots`**: plot **`status`** is no longer dropped when stored meta uses common ACF-style choice shapes (for example `value` / `label` arrays). Response shape unchanged.

### Added

- PHPUnit coverage for plot status meta normalisation (`PlotDatasetMapper`).

## 0.4.1 - 2026-04-29

### Fixed

- **`GET /wp-json/contextualwp-housebuilder/v1/plots`**: the **`limit`** query parameter is now applied (same **500** maximum as **`per_page`**). **`per_page`** is unchanged; when both appear in the query string, **`per_page`** takes precedence. Non-numeric or empty values for **`limit`** / **`per_page`** in the query fall back to the default page size; numeric values clamp to **1-500**. Response shape unchanged.

### Added

- PHPUnit coverage for plot list pagination resolution (`PlotsRestQueryLimits`); run **`composer test`** or **`vendor/bin/phpunit`**.

## 0.4.0 - 2026-04-28

### Added

- Read-only authenticated REST endpoint **`GET /wp-json/contextualwp-housebuilder/v1/plots`** (for example Contextual Console): published **plot-like** posts only, public monitoring fields (`id`, `wp_id`, `title`, `status`, `price`, `bedrooms`, `development`, `house_type`, `url`, `last_updated` where available; `null` when missing).
- Pagination query args `page` and `per_page` (default **500**, maximum **500**); response is a JSON array only (no total count in the body).
- Filter **`contextualwp_housebuilder_plot_meta_key_candidates`**: ordered post meta key lists per logical field for site-specific naming.
- Filter **`contextualwp_housebuilder_rest_plots_capability`**: override default **`edit_posts`** permission (aligned with ContextualWP editor-facing REST patterns).

## 0.3.1 - 2026-04-25

### Fixed

- Supported Composer-managed WordPress installs where the sector pack is autoloaded by the project/root Composer autoloader rather than plugin-local `vendor/autoload.php`.
- Improved the missing-class admin notice so it no longer incorrectly tells Composer-managed installs to run Composer inside the plugin directory.

### Documentation

- Clarified supported install modes for built release/manual installs and Composer-managed WordPress projects.
- Added manual bootstrap/autoload verification notes.

## 0.3.0 - 2026-04-08

Broadened, still **conservative** structural inference for housebuilder-style registrations; stricter taxonomy classifier handling; optional house-type / property-model detection when slug and label evidence is strong.

- **Structural detection**: Post types are classified using **normalised slug tokens**, compact slug forms, and selected **label-derived tokens** (no post or field values). Supports development-like, plot- or unit-like, pipeline-like, and (with a high bar) house-type- or property-model-like roles. **Exclusion tokens** on slugs suppress careers, blog, and similar CPTs from housebuilder inference.
- **Interpretation order**: Pipeline-like content takes precedence over house-type, development, and plot roles when multiple signals could apply.
- **Taxonomy classifier**: Plot-development classifier rows and taxonomy interpretation require taxonomies that **apply only to detected plot-like CPTs** and pass **stricter** development/scheme/site/community naming checks; label-derived matches require corroborating **slug tokens** to avoid substring false positives (for example "site" inside unrelated words).
- **Relationships**: Manifest relationship discovery uses the same detected endpoint sets (not a fixed trio of slugs), including pipeline to development edges where both sides are detected.

## 0.2.0 - 2026-03-31

First functional enhancement pass focused on structure consumers (manifest, REST schema, interpretation aggregate, ACF schema).

- **Manifest relationships**: Extends `contextualwp_manifest_schema_relationships` with rule-based edges for common housebuilder CPTs (`developments`, `plots`, `future_developments`), optional ACF relationship/post_object evidence between developments and plots, and conservative taxonomy to plot rows when a taxonomy matches generic "development" naming and applies only to plots.
- **Post type interpretation**: When matching public CPTs exist, adds a `housebuilder_pack` block to manifest and REST `post_types` entries with `entity_kind`, `summary`, and `typical_use` (or equivalent taxonomy roles).
- **Aggregate interpretation**: Contributes a `housebuilder_pack` subtree via `contextualwp_schema_interpretation` (post type and taxonomy interpretation maps for consumers that read the combined interpretation object).
- **ACF semantics**: Extends exported ACF field group data with per-field `semantic` objects (keyword substring rules on name, label, instructions) and rolled-up `semantic_groups` per group when unambiguous; ambiguous or tied matches emit no semantic tag.

Conservative behaviour: post types and taxonomies are detected from registration data and naming heuristics, not from content values. Sites that use different CPT slugs or taxonomy patterns may receive fewer or no automatic hints until inference is broadened.

## 0.1.0 - 2026-03-31

- Initial public scaffold for the ContextualWP Housebuilder sector pack.
- Safe bootstrap with graceful handling when ContextualWP core is missing or incompatible.
- Placeholder pack registration and service structure for future iteration.
