# Getting Started

// ... existing code ...

# Examples

## Basic Examples

### Single Video Download

```php
use Darkwob\YoutubeMp3Converter\Converter\YouTubeConverter;
use Darkwob\YoutubeMp3Converter\Progress\FileProgress;

// Initialize
$progress = new FileProgress(__DIR__ . '/progress');
$converter = new YouTubeConverter(
    __DIR__ . '/bin',
    __DIR__ . '/downloads',
    __DIR__ . '/temp',
    $progress
);

// Simple download
try {
    $result = $converter->processVideo('https://www.youtube.com/watch?v=VIDEO_ID');
    echo "Downloaded: " . $result->getTitle() . "\n";
    echo "File: " . $result->getOutputPath() . "\n";
    echo "Size: " . ($result->getSize() / 1024 / 1024) . " MB\n";
} catch (ConverterException $e) {
    echo "Error: " . $e->getMessage() . "\n";
}
```

### Multiple Videos Download

```php
$videos = [
    'https://www.youtube.com/watch?v=VIDEO_ID_1',
    'https://www.youtube.com/watch?v=VIDEO_ID_2',
    'https://www.youtube.com/watch?v=VIDEO_ID_3'
];

foreach ($videos as $video) {
    try {
        $result = $converter->processVideo($video);
        echo "Successfully downloaded: " . $result->getTitle() . "\n";
    } catch (ConverterException $e) {
        echo "Failed to download {$video}: " . $e->getMessage() . "\n";
        continue;
    }
}
```

## Advanced Examples

### Custom Quality and Format

```php
use Darkwob\YoutubeMp3Converter\Converter\Options\ConverterOptions;

// Create options
$options = new ConverterOptions();
$options
    ->setAudioFormat('mp3')
    ->setAudioQuality('320k')
    ->setAddMetadata(true)
    ->setAddThumbnail(true)
    ->setOutputTemplate('%(title)s - %(uploader)s.%(ext)s');

// Process with options
$result = $converter->processVideo($videoUrl, $options);
```

### Playlist Download with Filters

```php
$options = new ConverterOptions();
$options
    ->setPlaylistStart(1)
    ->setPlaylistEnd(10)
    ->setPlaylistItems('1,3,5-7')
    ->setIgnoreErrors(true);

$playlistUrl = 'https://www.youtube.com/playlist?list=PLAYLIST_ID';
$results = $converter->processPlaylist($playlistUrl, $options);

foreach ($results as $result) {
    echo "Downloaded: " . $result->getTitle() . "\n";
}
```

## Progress Tracking Examples

### Basic Progress Tracking

```php
$videoId = 'VIDEO_ID';
$converter->processVideo($videoUrl);

// Check progress
$progress = $converter->getProgress($videoId);
echo "Status: " . $progress->getStatus() . "\n";
echo "Progress: " . $progress->getPercentage() . "%\n";
echo "Message: " . $progress->getMessage() . "\n";
```

### Real-time Progress with Redis

```php
use Darkwob\YoutubeMp3Converter\Progress\RedisProgress;

// Setup Redis progress tracker
$redis = new \Redis();
$redis->connect('127.0.0.1', 6379);
$progress = new RedisProgress($redis);

// Initialize converter with Redis progress
$converter = new YouTubeConverter(
    __DIR__ . '/bin',
    __DIR__ . '/downloads',
    __DIR__ . '/temp',
    $progress
);

// Process video
$converter->processVideo($videoUrl);

// Check progress in real-time
while (true) {
    $status = $progress->get($videoId);
    if ($status['status'] === 'completed') {
        echo "Download completed!\n";
        break;
    } elseif ($status['status'] === 'error') {
        echo "Error: " . $status['message'] . "\n";
        break;
    }
    echo "Progress: " . $status['percentage'] . "%\n";
    sleep(1);
}
```

## Error Handling Examples

### Basic Error Handling

```php
try {
    $result = $converter->processVideo($videoUrl);
} catch (ConverterException $e) {
    switch ($e->getCode()) {
        case ConverterException::VIDEO_NOT_FOUND:
            echo "Video was not found or has been removed\n";
            break;
        case ConverterException::NETWORK_ERROR:
            echo "Network connection error\n";
            break;
        case ConverterException::CONVERSION_FAILED:
            echo "Failed to convert video\n";
            break;
        case ConverterException::FFMPEG_ERROR:
            echo "FFmpeg error: " . $e->getMessage() . "\n";
            break;
        default:
            echo "Unknown error: " . $e->getMessage() . "\n";
    }
}
```

### Advanced Error Recovery

```php
class VideoDownloader {
    private $converter;
    private $maxRetries = 3;
    private $retryDelay = 5; // seconds

    public function downloadWithRetry($videoUrl) {
        $attempts = 0;
        while ($attempts < $this->maxRetries) {
            try {
                return $this->converter->processVideo($videoUrl);
            } catch (ConverterException $e) {
                $attempts++;
                if ($e->getCode() === ConverterException::NETWORK_ERROR) {
                    if ($attempts < $this->maxRetries) {
                        echo "Network error, retrying in {$this->retryDelay} seconds...\n";
                        sleep($this->retryDelay);
                        continue;
                    }
                }
                throw $e; // Re-throw if not a network error or max retries reached
            }
        }
        throw new ConverterException("Max retry attempts reached");
    }
}
```