# API Documentation: Catalog - Get Items by Friendly ID

## API Summary

**Endpoint:** `{{base_url}}/catalogs/{{catalog_friendly_id}}/items`

**Method:** GET

**Purpose:** Retrieves catalog information and associated items (videos/content) for a specific catalog identified by its friendly ID.

**Authentication:** Required via query parameters

### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `auth_token` | string | Yes | Authentication token for API access |
| `region` | string | Yes | Region code for content filtering |

### Use Case
This endpoint is used to fetch all video content items within a specific catalog (e.g., "Kids Rhymes" catalog), including metadata, thumbnails, access controls, and playback URLs.

---

## Response Structure

### Root Level

```json
{
  "data": {
    // Catalog metadata and items array
  }
}
```

### Data Object Structure

#### Catalog Metadata

| Field | Type | Description |
|-------|------|-------------|
| `catalog_id` | string | Unique identifier for the catalog |
| `name` | string | Display name of the catalog |
| `friendly_id` | string | URL-friendly identifier (e.g., "kids-rhymes") |
| `catalog_type` | string | Type of catalog (e.g., "media") |
| `layout_type` | string | Layout type for rendering (e.g., "video") |
| `theme` | string | Theme identifier |
| `plan_category_type` | string | Category type (e.g., "kids") |
| `sequence_no` | integer | Display order sequence |
| `meta_title` | string | SEO meta title |
| `meta_description` | string | SEO meta description |
| `meta_keywords` | string | SEO keywords |
| `enable_channel` | string | Channel enablement flag |
| `total_items_count` | integer | Total number of items in catalog |
| `count` | integer | Number of items in current response |

#### Catalog Images Object

| Field | Type | Description |
|-------|------|-------------|
| `l_large.url` | string | Large landscape image URL |
| `l_medium.url` | string | Medium landscape image URL |
| `p_small.url` | string | Small portrait image URL |

#### Item Thumbnails Array

Array of thumbnail configuration objects for items in this catalog:

| Field | Type | Description |
|-------|------|-------------|
| `display_name` | string | Human-readable thumbnail name |
| `resolution` | string | Image dimensions (e.g., "1920x1080") |
| `tag` | string | Identifier tag (e.g., "xl_image_16_9") |
| `default_image` | string | Default fallback image URL |
| `is_default` | boolean | Whether this is a default thumbnail |

Common thumbnail tags:
- `xl_image_2_3` - Extra large 2:3 aspect ratio
- `xl_image_1_1` - Extra large 1:1 square
- `xl_image_16_9` - Extra large 16:9 widescreen
- `xl_image_16_5` - Extra large 16:5 banner
- `medium_3_4`, `medium_4_3` - Medium aspect ratios
- `featured_banner_13_4` - Featured banner
- `landscape_tile_14_8` - Landscape tile
- `portrait_6_9` - Portrait format
- `detail_banner_16_9` - Detail page banner

#### Episodetype Tags Array

Configuration for episode/content type categorization:

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Type identifier (e.g., "video_songs") |
| `display_title` | string | Display name |
| `layout_type` | string | Layout configuration |
| `layout_structure` | array | Layout structure definition |

#### Catalog Object

Nested catalog reference object:

| Field | Type | Description |
|-------|------|-------------|
| `friendly_id` | string | Catalog friendly identifier |
| `layout_type` | string | Layout type |
| `id` | string | Catalog ID |
| `plan_category_type` | string | Plan category |
| `layout_scheme` | string | Layout scheme identifier |

---

### Items Array

Each item in the `items` array represents a video/content piece with the following structure:

#### Core Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Primary title of the content |
| `showcase_title` | string | Alternative display title |
| `content_id` | string | Unique content identifier |
| `friendly_id` | string | URL-friendly identifier |
| `asset_id` | string | Asset tracking ID |
| `status` | string | Publication status (e.g., "published") |
| `sequence_no` | integer | Display order within catalog |
| `catalog_id` | string | Parent catalog ID |
| `catalog_name` | string | Parent catalog name |
| `age_rating` | string | Content age rating (e.g., "All") |
| `duration` | integer | Duration in seconds |
| `duration_string` | string | Formatted duration (HH:MM:SS) |
| `rating` | number | Content rating score |
| `release_date` | integer | Unix timestamp |
| `release_date_string` | string | ISO 8601 formatted date |
| `release_date_uts` | integer | Unix timestamp (seconds) |

#### Content Description

| Field | Type | Description |
|-------|------|-------------|
| `description` | string | Full content description |
| `short_description` | string | Brief content summary |
| `keywords` | string | Comma-separated keywords |
| `content_descriptors` | string | Content type descriptors |
| `alternate_title` | string | Alternative title |
| `item_caption` | string | Display caption |

#### Media Information

| Field | Type | Description |
|-------|------|-------------|
| `language` | string | Primary audio language |
| `audio_languages` | array | List of available audio languages |
| `subtitle_languages` | array | Available subtitle languages |
| `media_type` | string | Type of media (e.g., "video_songs") |
| `theme` | string | Content theme |
| `sub_theme` | string | Sub-theme identifier |
| `genres` | array | Genre identifiers |
| `display_genres` | array | Display genre names |
| `sub_genres` | array | Sub-genre identifiers |
| `display_sub_genres` | array | Display sub-genre names |

#### People/Credits

| Field | Type | Description |
|-------|------|-------------|
| `star_cast` | array | Cast members |
| `director` | array | Directors |
| `producer` | array | Producers |
| `singers` | array | Singers/vocalists |
| `music_directors` | array | Music directors |
| `music_composer` | array | Music composers |
| `lyricist` | array | Lyricists |
| `content_provider` | array | Content providers |

#### Thumbnails Object

Object containing multiple thumbnail variations with URLs:

```json
{
  "xl_image_16_9": { "url": "..." },
  "large_16_9": { "url": "..." },
  "medium_16_9": { "url": "..." },
  "small_16_9": { "url": "..." },
  "xl_image_2_3": { "url": "..." },
  "large_2_3": { "url": "..." },
  "medium_2_3": { "url": "..." },
  "small_2_3": { "url": "..." },
  "xl_image_1_1": { "url": "..." },
  "large_1_1": { "url": "..." },
  "medium_1_1": { "url": "..." },
  "small_1_1": { "url": "..." },
  "xl_image_16_5": { "url": "..." },
  "small_16_5": { "url": "..." },
  "medium_3_4": { "url": "..." },
  "medium_4_3": { "url": "..." },
  "featured_banner_13_4": { "url": "..." },
  "landscape_tile_14_8": { "url": "..." },
  "portrait_6_9": { "url": "..." },
  "detail_banner_16_9": { "url": "..." }
}
```

#### Playback Information

| Field | Type | Description |
|-------|------|-------------|
| `smart_url` | string | Smart URL for playback |
| `embed_urls` | string | Embeddable URLs |
| `embedurl_type` | string | Type of embed URL (e.g., "saranyu_url") |
| `play_url` | object | Playback URL object with platform-specific URLs |
| `play_url_type` | string | Type of play URL |
| `is_embeddable` | boolean | Whether content can be embedded |
| `media_file_name` | string | Original media file name |
| `aws_smart_url` | string | AWS smart URL |
| `srt_url` | string | Subtitle file URL |

**Play URL Object Structure:**
```json
{
  "saranyu": {
    "url": "playback-url"
  }
}
```

#### Skip & Credits

| Field | Type | Description |
|-------|------|-------------|
| `skip_intro` | boolean | Whether intro can be skipped |
| `skip_start_time` | string/null | Skip intro start time |
| `skip_end_time` | string/null | Skip intro end time |
| `credit_available` | boolean | Whether credits are available |
| `credit_start_time` | string/null | Credits start time |

#### Access Control Object

Comprehensive access and monetization settings:

| Field | Type | Description |
|-------|------|-------------|
| `access_control_id` | string | Access control configuration ID |
| `title` | string | Access control title |
| `is_free` | boolean | Whether content is free |
| `premium_tag` | boolean | Premium content indicator |
| `tvapp_control` | boolean | TV app control flag |
| `ads_available` | boolean | Whether ads are enabled |
| `login_required` | boolean | Login requirement |
| `start_date` | string | Access start date (ISO 8601) |
| `end_date` | string | Access end date (ISO 8601) |

**Pre-Roll Settings:**
```json
{
  "mobile_ads_url": "string",
  "android_ads_url": "string",
  "ios_ads_url": "string",
  "web_ads_url": "string",
  "tvapps_ads_url": "string",
  "android_tv": "string",
  "fire_tv": "string",
  "apple_tv": "string",
  "webos_tv": "string",
  "ads_url": "string",
  "active": boolean,
  "type": "string (e.g., 'VAST')"
}
```

**Mid-Roll Settings:**
```json
{
  "mid_role_frequency": integer (seconds between ads),
  "midroll_position": array,
  // ... same platform URLs as pre-roll
}
```

**Post-Roll Settings:**
```json
{
  // Same structure as pre-roll
}
```

**Overlay Settings:**
```json
{
  "overlay_frequency": integer,
  // ... platform URLs
}
```

#### Engagement Metrics

| Field | Type | Description |
|-------|------|-------------|
| `view_count` | integer | Total view count |
| `view_count_flag` | string | View counting enabled flag |
| `like_count` | integer | Total likes |
| `no_of_user_rated` | integer | Number of user ratings |
| `average_user_rating` | string | Average rating (numeric string) |

#### SEO & Sharing

| Field | Type | Description |
|-------|------|-------------|
| `seo_web_url` | string | SEO-friendly web URL path |
| `share_url` | string | Public sharing URL |
| `internal_share_url` | string | Internal deep link URL |
| `deeplink_url` | string | Mobile deep link (custom scheme) |
| `utm_url` | string | UTM-tagged tracking URL |
| `webos_share_url` | string | WebOS-specific share URL |

#### Multi-language (ML) Fields

Fields with `ml_` prefix for multi-language support:

| Field | Type | Description |
|-------|------|-------------|
| `ml_title` | string | Localized title |
| `ml_display_title` | string | Localized display title |
| `ml_short_description` | string | Localized short description |
| `ml_long_description` | string | Localized long description |
| `ml_synopsis` | string | Localized synopsis |
| `ml_genres` | array | Localized genres |
| `ml_language` | array | Language list |
| `ml_showcase_title` | string | Localized showcase title |
| `ml_item_caption` | string | Localized caption |

#### Content Features

| Field | Type | Description |
|-------|------|-------------|
| `is_downloadable` | boolean | Download availability |
| `is_logo_required` | boolean | Whether logo overlay is required |
| `is_embeddable` | boolean | Embeddability flag |
| `is_4k` | boolean | 4K resolution availability |
| `is_dolby_digital` | boolean | Dolby Digital audio availability |
| `is_red_hot` | boolean | Featured/trending flag |
| `is_google_watch_feed` | boolean | Google Watch feed inclusion |

#### Publishing Dates

| Field | Type | Description |
|-------|------|-------------|
| `published_date` | string | Publication date |
| `ott_play_publish_date` | string | OTT platform publish date |
| `ott_play_cancel_date` | string | OTT cancellation date |
| `tata_sky_publish_date` | string | Tata Sky platform date |
| `watcho_publish_date` | string | Watcho platform date |
| `vodafone_fiji_publish_date` | string | Vodafone Fiji date |
| `sun_publish_date` | string | Sun platform date |

#### Monetization

| Field | Type | Description |
|-------|------|-------------|
| `content_definition` | string | Content type (SVOD/AVOD/TVOD) |
| `mx_content_definition` | string | MX-specific content definition |
| `svod` | array | SVOD configurations |
| `tvod` | array | TVOD configurations |
| `buy_tag` | string | Purchase tag |
| `redeem_ticket` | string | Ticket redemption info |

#### Preview Configuration

| Field | Type | Description |
|-------|------|-------------|
| `preview.preview_available` | boolean | Preview availability |
| `preview.preview_start` | string | Preview start time |
| `preview.preview_end` | string | Preview end time |
| `preview.ext_preview_url` | string | External preview URL |
| `preview.ext_previews` | array | Additional preview URLs |
| `preview.preview_url` | string | Primary preview URL |
| `override_preview` | string | Preview override setting |
| `preview_playback_time` | string | Preview playback duration |

#### Tobacco/Guidelines

| Field | Type | Description |
|-------|------|-------------|
| `tobacco_ad_available` | boolean | Tobacco warning availability |
| `start_end_time_tobacco_ad` | array | Tobacco ad timing intervals |
| `tobacco_guideline_id` | string | Guideline reference ID |
| `tobacco_ad_interval_time` | string | Ad interval timing |
| `tobacco_ad_video_available` | boolean | Video warning availability |
| `guideline_id` | string | Content guideline ID |

**Preview Tobacco Guidelines Object:**
```json
{
  "tobacco_ad_available": boolean,
  "start_end_time_tobacco_ad": array,
  "id": "string",
  "title": "string",
  "description": "string",
  "thumbnails": {
    "web": "url",
    "android": "url",
    "ios": "url",
    "tv_apps": "url"
  },
  "thumbnails_logo": {
    "web_sticker": "url",
    "android_sticker": "url",
    "ios_sticker": "url",
    "tv_apps_sticker": "url"
  },
  "tobacco_ad_video": {
    "tobacco_ad_video_m3u8": "url",
    "tobacco_ad_video_mp4": "url"
  },
  "disclaimer_frequency": "string",
  "tobacco_ad_video_available": boolean
}
```

#### Advertisements

| Field | Type | Description |
|-------|------|-------------|
| `midrollads_intervals` | array | Midroll ad time intervals |

#### Search & Discovery

| Field | Type | Description |
|-------|------|-------------|
| `alias_title` | array | Alternative title spellings for search |
| `custom_fields` | object | Custom metadata fields |
| `add_metadata` | object | Additional metadata |
| `item_additional_data` | object | Extra item data |

#### Distribution

| Field | Type | Description |
|-------|------|-------------|
| `cms_bucket` | array | CMS distribution buckets (e.g., ["ALL", "KSA"]) |
| `channel_ids` | array | Associated channel IDs |

#### Additional Fields

| Field | Type | Description |
|-------|------|-------------|
| `cbfc_rating` | string | CBFC (censor board) rating |
| `religion` | string | Religious categorization |
| `diety` | string | Deity association |
| `associated_image` | string | Associated image URL |
| `original_tag` | string | Original content tag |
| `people` | array | People associated with content |
| `language_list` | array | Language list |

---

## Response Example Summary

**Status Code:** 200 OK

**Content Type:** application/json

**Sample Response:**
- **Catalog:** "Kids Rhymes" (ID: 5b91468ec1df4113ce00004d)
- **Total Items:** 314
- **Items Returned:** 12 (in this sample)
- **Content Type:** Video songs/rhymes
- **Languages:** English, Hindi, Tamil, Telugu
- **Target Audience:** Kids
- **Monetization:** Mixed (SVOD/AVOD)

---

## Item Object Complete Field List

### Identification
- `title`, `content_id`, `friendly_id`, `asset_id`, `catalog_id`, `guideline_id`

### Display & SEO
- `showcase_title`, `meta_title`, `meta_keywords`, `meta_description`, `seo_web_url`

### Media
- `duration`, `duration_string`, `media_type`, `theme`, `sub_theme`, `media_file_name`

### Localization
- `language`, `audio_languages`, `ml_*` fields

### Categorization
- `genres`, `display_genres`, `sub_genres`, `display_sub_genres`

### Playback
- `smart_url`, `embed_urls`, `play_url`, `aws_smart_url`, `srt_url`

### Visuals
- `thumbnails` (20+ variations), `thumbnail_list`

### Access & Rights
- `access_control` (comprehensive ad and access settings)

### Engagement
- `view_count`, `like_count`, `average_user_rating`, `no_of_user_rated`

### Features
- `skip_*`, `credit_*`, `is_downloadable`, `is_embeddable`, `is_4k`, `is_dolby_digital`

### Distribution
- Platform-specific publish dates, `cms_bucket`

### Search
- `alias_title` (extensive alternative spellings), `keywords`

### URLs & Sharing
- `share_url`, `internal_share_url`, `deeplink_url`, `utm_url`, `webos_share_url`

### Warnings & Guidelines
- `tobacco_*` fields, `preview_tobacco_guidelines`

### Catalog Reference
- `catalog_object` (nested with catalog details)

---

## Notes

1. **Thumbnails:** The API provides 14-20 different thumbnail sizes and aspect ratios for various display contexts (mobile, web, TV, etc.)

2. **Access Control:** Highly granular with platform-specific ad URLs for pre-roll, mid-roll, post-roll, and overlay ads

3. **Multi-Platform:** Content URLs and settings are provided for Android, iOS, Web, TV apps (Fire TV, Apple TV, WebOS, Android TV)

4. **SEO Optimization:** Extensive alias_title array with character-level variations for search optimization

5. **Monetization Models:** Support for SVOD (Subscription), AVOD (Ad-supported), and TVOD (Transactional) models

6. **Regional Content:** Content can be filtered by region and distributed across different CMS buckets

7. **Content Safety:** Tobacco ad warnings and guidelines with platform-specific images and videos
