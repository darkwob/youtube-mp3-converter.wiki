# Getting Started

// ... existing code ...

# API Reference

## YouTubeConverter Class

Main class for handling video conversions.

```php
namespace Darkwob\YoutubeMp3Converter\Converter;

class YouTubeConverter implements ConverterInterface
{
    /**
     * Constructor
     * @param string $binPath       Path to FFmpeg binary directory
     * @param string $downloadPath  Path to download directory
     * @param string $tempPath      Path to temporary directory
     * @param ProgressInterface $progress Progress tracker instance
     */
    public function __construct(
        string $binPath,
        string $downloadPath,
        string $tempPath,
        ProgressInterface $progress
    );

    /**
     * Process a single video
     * @param string $url           YouTube video URL
     * @param ConverterOptions|null $options Custom options
     * @return ConversionResult
     * @throws ConverterException
     */
    public function processVideo(
        string $url,
        ?ConverterOptions $options = null
    ): ConversionResult;

    /**
     * Process a playlist
     * @param string $url           YouTube playlist URL
     * @param ConverterOptions|null $options Custom options
     * @return ConversionResult[]
     * @throws ConverterException
     */
    public function processPlaylist(
        string $url,
        ?ConverterOptions $options = null
    ): array;

    /**
     * Get progress information
     * @param string $id            Video/Process ID
     * @return ProgressData
     */
    public function getProgress(string $id): ProgressData;

    /**
     * Clean up temporary files
     * @param int $hours            Delete files older than X hours
     * @return bool
     */
    public function cleanup(int $hours = 24): bool;
}
```

## ConverterOptions Class

Configuration options for conversion process.

```php
namespace Darkwob\YoutubeMp3Converter\Converter\Options;

class ConverterOptions
{
    /**
     * Set audio format
     * @param string $format        Format (mp3, aac, wav, etc.)
     * @return self
     */
    public function setAudioFormat(string $format): self;

    /**
     * Set audio quality
     * @param string $quality       Quality (128k, 192k, 320k, etc.)
     * @return self
     */
    public function setAudioQuality(string $quality): self;

    /**
     * Enable/disable metadata
     * @param bool $add            Whether to add metadata
     * @return self
     */
    public function setAddMetadata(bool $add): self;

    /**
     * Enable/disable thumbnail
     * @param bool $add            Whether to add thumbnail
     * @return self
     */
    public function setAddThumbnail(bool $add): self;

    /**
     * Set output filename template
     * @param string $template      Filename template
     * @return self
     */
    public function setOutputTemplate(string $template): self;
}
```

## ProgressInterface

Interface for progress tracking implementations.

```php
namespace Darkwob\YoutubeMp3Converter\Progress\Interfaces;

interface ProgressInterface
{
    /**
     * Update progress information
     * @param string $id           Process ID
     * @param array $data          Progress data
     * @return bool
     */
    public function update(string $id, array $data): bool;

    /**
     * Get progress information
     * @param string $id           Process ID
     * @return array|null
     */
    public function get(string $id): ?array;

    /**
     * Delete progress information
     * @param string $id           Process ID
     * @return bool
     */
    public function delete(string $id): bool;
}
```

## ConversionResult Class

Result object returned after conversion.

```php
namespace Darkwob\YoutubeMp3Converter\Converter;

class ConversionResult
{
    /**
     * Get output file path
     * @return string
     */
    public function getOutputPath(): string;

    /**
     * Get video title
     * @return string
     */
    public function getTitle(): string;

    /**
     * Get video ID
     * @return string
     */
    public function getVideoId(): string;

    /**
     * Get file format
     * @return string
     */
    public function getFormat(): string;

    /**
     * Get file size in bytes
     * @return int
     */
    public function getSize(): int;

    /**
     * Get duration in seconds
     * @return int
     */
    public function getDuration(): int;
}
```

## Exception Classes

Available exception classes for error handling.

```php
namespace Darkwob\YoutubeMp3Converter\Converter\Exceptions;

class ConverterException extends \Exception
{
    const VIDEO_NOT_FOUND = 404;
    const NETWORK_ERROR = 500;
    const CONVERSION_FAILED = 600;
    const INVALID_URL = 400;
    const FFMPEG_ERROR = 601;
    const PERMISSION_ERROR = 403;
    const DISK_SPACE_ERROR = 507;
}

namespace Darkwob\YoutubeMp3Converter\Progress\Exceptions;

class ProgressException extends \Exception
{
    const STORAGE_ERROR = 700;
    const INVALID_DATA = 701;
    const CONNECTION_ERROR = 702;
}
```