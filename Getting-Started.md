# Getting Started

## Prerequisites

Before installing the YouTube MP3 Converter, make sure you have:

- PHP 8.0 or higher
- Composer installed
- Redis server (optional, for progress tracking)
- FFmpeg installed on your system
- Sufficient disk space for downloads

## Installation

1. Install via Composer:
```bash
composer require darkwob/youtube-mp3-converter
```

2. Install FFmpeg (if not already installed):

### For Windows:
- Download FFmpeg from official website
- Add FFmpeg to system PATH

### For Linux:
```bash
sudo apt update
sudo apt install ffmpeg
```

### For macOS:
```bash
brew install ffmpeg
```

## Basic Setup

1. Create a new instance of the converter:

```php
use Darkwob\YoutubeMp3Converter\Converter\YouTubeConverter;
use Darkwob\YoutubeMp3Converter\Progress\FileProgress;

// Define your directories
define('BASE_DIR', __DIR__);
define('BIN_DIR', BASE_DIR . '/bin');
define('DOWNLOAD_DIR', BASE_DIR . '/downloads');
define('TEMP_DIR', BASE_DIR . '/temp');
define('PROGRESS_DIR', BASE_DIR . '/progress');

// Create progress tracker
$progress = new FileProgress(PROGRESS_DIR);

// Initialize converter
$converter = new YouTubeConverter(
    BIN_DIR,
    DOWNLOAD_DIR,
    TEMP_DIR,
    $progress
);
```

## Directory Structure

```
your-project/
├── bin/           # FFmpeg binary location
├── downloads/     # Downloaded MP3 files
├── temp/         # Temporary files
├── progress/     # Progress tracking files
└── vendor/       # Composer dependencies
```

## Environment Variables

Create a `.env` file in your project root:

```env
FFMPEG_PATH=/path/to/ffmpeg
DOWNLOAD_DIR=/path/to/downloads
TEMP_DIR=/path/to/temp
REDIS_HOST=localhost     # Optional
REDIS_PORT=6379         # Optional
REDIS_PASSWORD=null     # Optional
```

## Permissions

Ensure these directories have proper write permissions:

```bash
chmod 755 downloads/
chmod 755 temp/
chmod 755 progress/
```

## Next Steps

- Check out [Basic Usage](Basic-Usage) for conversion examples
- Learn about [Advanced Configuration](Advanced-Configuration)
- Review [Security Best Practices](Security-Best-Practices) 