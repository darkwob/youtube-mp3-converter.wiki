# Getting Started

// ... existing code ...

# Troubleshooting

## Common Issues

### FFmpeg Not Found

**Problem:** Error message "FFmpeg binary not found" or similar.

**Solution:**
1. Ensure FFmpeg is installed:
```bash
# Check FFmpeg installation
ffmpeg -version

# Install if missing
# Windows: Download from ffmpeg.org
# Linux:
sudo apt update && sudo apt install ffmpeg
# macOS:
brew install ffmpeg
```

2. Verify the path in your `.env` file:
```env
FFMPEG_PATH=/path/to/ffmpeg
```

### Permission Denied

**Problem:** "Permission denied" errors when writing files.

**Solution:**
```bash
# Set correct permissions
chmod 755 downloads/
chmod 755 temp/
chmod 755 progress/

# Or for web server user (e.g., www-data)
chown www-data:www-data downloads/ temp/ progress/
```

### Memory Limit Exceeded

**Problem:** PHP memory limit errors during conversion.

**Solution:**
1. Increase PHP memory limit in `php.ini`:
```ini
memory_limit = 256M
```

2. Or in your script:
```php
ini_set('memory_limit', '256M');
```

### Network Issues

**Problem:** Timeouts or connection errors.

**Solution:**
```php
$options = new ConverterOptions();
$options
    ->setNetworkTimeout(30)
    ->setMaxRetries(3)
    ->setProxy('socks5://127.0.0.1:1080'); // If needed
```

## Dependencies

### Required PHP Extensions

Ensure these PHP extensions are installed:

```bash
# Check installed extensions
php -m | grep -E "curl|json|mbstring|redis"

# Install missing extensions
# Ubuntu/Debian:
sudo apt install php8.0-curl php8.0-json php8.0-mbstring php8.0-redis

# macOS:
brew install php@8.0
brew install php@8.0-redis

# Windows:
# Enable extensions in php.ini
extension=curl
extension=json
extension=mbstring
extension=redis
```

### Composer Dependencies

If you encounter dependency conflicts:

```bash
# Clear composer cache
composer clear-cache

# Update dependencies
composer update

# Install with specific versions
composer require predis/predis:^2.0
composer require php-ffmpeg/php-ffmpeg:^1.0
```

## Error Messages

### Common Error Codes

```php
// Video Related
404: "Video not found or removed"
400: "Invalid video URL"
403: "Access denied or private video"

// Network Related
500: "Network connection error"
502: "Bad gateway"
504: "Gateway timeout"

// Conversion Related
600: "Conversion process failed"
601: "FFmpeg error"
602: "Output format not supported"

// Storage Related
507: "Insufficient disk space"
700: "Storage error"
701: "Invalid data format"
```

### Debug Mode

Enable debug mode for detailed error messages:

```php
use Darkwob\YoutubeMp3Converter\Converter\Options\ConverterOptions;

$options = new ConverterOptions();
$options->setDebug(true);

// Or in .env
DEBUG_MODE=true
```

## FAQ

### Q: Why is the conversion slow?
**A:** Several factors can affect conversion speed:
- Network bandwidth
- Server CPU load
- Video quality/length
- FFmpeg settings

Try optimizing with:
```php
$options = new ConverterOptions();
$options
    ->setAudioQuality('192k')  // Lower quality
    ->setBufferSize(1024 * 512)  // Smaller buffer
    ->setThreads(2);  // Limit CPU usage
```

### Q: Can I download age-restricted videos?
**A:** Yes, but you need to:
1. Use authentication
2. Comply with YouTube's terms
```php
$options = new ConverterOptions();
$options->setCookieFile('/path/to/cookies.txt');
```

### Q: How to handle large playlists?
**A:** Use pagination and batch processing:
```php
$options = new ConverterOptions();
$options
    ->setPlaylistStart(1)
    ->setPlaylistEnd(10)
    ->setMaxDownloads(5)
    ->setIgnoreErrors(true);
```

### Q: Redis connection issues?
**A:** Check Redis configuration:
```php
// Test Redis connection
try {
    $redis = new \Redis();
    $redis->connect('127.0.0.1', 6379);
    $redis->ping();
} catch (\Exception $e) {
    echo "Redis connection failed: " . $e->getMessage();
}

// Use Predis for more flexibility
$predis = new \Predis\Client([
    'scheme' => 'tcp',
    'host'   => '127.0.0.1',
    'port'   => 6379,
    'password' => null,
    'database' => 0
]);
```