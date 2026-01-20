# Karaoke App Song Management

## Adding Songs

To add new songs to the karaoke app, edit the `songs.json` file.

Each song entry has the format:
```json
"SONG_ID": {
    "title": "Song Title",
    "artist": "Artist Name",
    "videoID": "YouTube Video URL or ID"
}
```

- **SONG_ID**: A unique number (e.g., 1001, 1002, etc.)
- **title**: The song title
- **artist**: The artist or band name
- **videoID**: Full YouTube URL (https://www.youtube.com/watch?v=VIDEOID) or just the video ID

### Important Notes:
- Ensure the YouTube video allows embedding (most official karaoke videos do not allow embedding due to copyright).
- Test the video URL to make sure it works in an iframe.
- Save the file and refresh the karaoke app page to see the new songs.

### Example:
```json
"1001": {
    "title": "Sample Song",
    "artist": "Sample Artist",
    "videoID": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
}
```

## Filipino Songs Suggestion
For Filipino songs or popular in the Philippines, search for karaoke versions on YouTube that allow embedding. Some channels like "Karaoke Philippines" or similar may have embeddable videos.