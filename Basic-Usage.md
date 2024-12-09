# Getting Started

## Next Steps

- Check out [Basic Usage](Basic-Usage) for conversion examples
- Learn about [Advanced Configuration](Advanced-Configuration)
- Review [Security Best Practices](Security-Best-Practices) 

# Basic Usage

## Simple Conversion

Convert a single YouTube video to MP3:

```php
// Initialize converter (as shown in Basic Setup)
$videoUrl = 'https://www.youtube.com/watch?v=VIDEO_ID';

try {
    $result = $converter->processVideo($videoUrl);
    echo "Download completed: " . $result->getOutputPath();
} catch (ConverterException $e) {
    echo "Error: " . $e->getMessage();
}
```

## Progress Tracking

Track conversion progress:

```php
$videoId = 'VIDEO_ID';
$progress = $converter->getProgress($videoId);

echo "Status: " . $progress->getStatus();
echo "Progress: " . $progress->getPercentage() . "%";
echo "Message: " . $progress->getMessage();
```

## Playlist Processing

Convert an entire YouTube playlist:

```php
$playlistUrl = 'https://www.youtube.com/playlist?list=PLAYLIST_ID';

try {
    $results = $converter->processPlaylist($playlistUrl);
    foreach ($results as $result) {
        echo "Downloaded: " . $result->getTitle() . "\n";
    }
} catch (ConverterException $e) {
    echo "Error: " . $e->getMessage();
}
```

## Advanced Options

Customize conversion settings:

```php
use Darkwob\YoutubeMp3Converter\Converter\Options\ConverterOptions;

$options = new ConverterOptions();
$options
    ->setAudioFormat('mp3')
    ->setAudioQuality('320k')
    ->setAddMetadata(true)
    ->setAddThumbnail(true)
    ->setOutputTemplate('%(title)s.%(ext)s');

$result = $converter->processVideo($videoUrl, $options);
```

## Error Handling

Handle common errors:

```php
use Darkwob\YoutubeMp3Converter\Converter\Exceptions\ConverterException;

try {
    $result = $converter->processVideo($videoUrl);
} catch (ConverterException $e) {
    switch ($e->getCode()) {
        case ConverterException::VIDEO_NOT_FOUND:
            echo "Video not found or removed";
            break;
        case ConverterException::NETWORK_ERROR:
            echo "Network connection error";
            break;
        case ConverterException::CONVERSION_FAILED:
            echo "Conversion process failed";
            break;
        default:
            echo "An error occurred: " . $e->getMessage();
    }
}
```

## Cleanup

Clean temporary files:

```php
// Automatically clean files older than 24 hours
$converter->cleanup(24);

// Or manually clean specific files
$converter->cleanupFile($filePath);
```