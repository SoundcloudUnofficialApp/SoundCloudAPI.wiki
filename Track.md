# Track

``` swift
public struct Track: Codable
```

## Inheritance

`Codable`

## Properties

### `id`

``` swift
let id: Int
```

### `user_id`

``` swift
let user_id: Int
```

### `user`

``` swift
let user: User
```

### `title`

``` swift
let title: String
```

### `permalink`

``` swift
let permalink: String
```

### `permalink_url`

``` swift
let permalink_url: String
```

### `uri`

``` swift
let uri: String
```

### `sharing`

``` swift
let sharing: Sharing
```

### `embeddable_by`

``` swift
let embeddable_by: EmbeddableBy?
```

### `artwork_url`

``` swift
let artwork_url: String?
```

### `description`

``` swift
let description: String?
```

### `label`

``` swift
let label: User
```

### `duration`

``` swift
let duration: Int64
```

### `genre`

``` swift
let genre: String?
```

### `created_at`

``` swift
let created_at: String
```

### `purchase_url`

``` swift
let purchase_url: String?
```

### `tag_list`

``` swift
let tag_list: String
```

### `label_id`

``` swift
let label_id: Int64?
```

### `label_name`

``` swift
let label_name: String?
```

### `release`

``` swift
let release: Int?
```

### `release_day`

``` swift
let release_day: Int?
```

### `release_month`

``` swift
let release_month: Int?
```

### `release_year`

``` swift
let release_year: Int?
```

### `streamable`

``` swift
let streamable: Bool
```

### `downloadable`

``` swift
let downloadable: Bool
```

### `state`

``` swift
let state: EncodingState
```

### `license`

``` swift
let license: License
```

### `track_type`

``` swift
let track_type: TrackType?
```

### `waveform_url`

``` swift
let waveform_url: String
```

### `download_url`

``` swift
let download_url: String
```

### `stream_url`

``` swift
let stream_url: String
```

### `comment_count`

``` swift
let comment_count: Int
```

### `download_count`

``` swift
let download_count: Int
```

### `playback_count`

``` swift
let playback_count: Int
```

### `video_url`

``` swift
let video_url: String?
```

### `bpm`

``` swift
let bpm: Int?
```

### `commentable`

``` swift
let commentable: Bool
```

### `isrc`

``` swift
let isrc: String?
```

### `key_signature`

``` swift
let key_signature: String?
```

### `favoritings_count`

``` swift
let favoritings_count: Int
```

### `original_format`

``` swift
let original_format: String
```

### `original_content_size`

``` swift
let original_content_size: Int64
```

### `created_with`

``` swift
let created_with: App
```

### `attachments_uri`

``` swift
let attachments_uri: String?
```

### `thumbnailURL`

``` swift
var thumbnailURL: URL?
```

### `artworkURL`

t500x500

``` swift
var artworkURL: URL?
```

## Methods

### `getURL(for:)`

``` swift
func getURL(for type: ArtworkType) -> URL?
```
