# WhatsApp to Google Drive Document Pipeline

A Python-based automation tool to extract, catalog, and archive documents from WhatsApp conversations directly to Google Drive. This project intelligently downloads documents, avoids duplicates using checksums, and maintains organized records of synced content.

## Features

- **Automated Document Extraction**: Scans WhatsApp data storage for documents (PDF, DOCX, XLSX, PPTX, etc.)
- **Duplicate Detection**: Uses SHA256 checksums to prevent re-downloading the same files
- **Google Drive Integration**: Automatically organizes downloaded documents in Google Drive with proper naming
- **Daily Tracking**: Maintains daily size reports to monitor storage usage and sync progress
- **Contact/Group Mapping**: Maps WhatsApp contact IDs to readable names for better organization
- **Archive Catalog**: Builds and maintains an index of all synced documents for quick reference

## Project Structure

```
├── whatsapp_to_gdrive_documents.py  # Main workflow - coordinates the entire sync process
├── daily_sizes_report.py            # Generates daily storage usage reports
├── rebuild_catalog.py               # Rebuilds the document index/catalog
├── search_archives.py               # Searches and retrieves archived documents
├── title_map.json                   # Configuration mapping contact/group IDs to display names
└── .gitignore                       # Excludes data files from version control
```

## Scripts Overview

### `whatsapp_to_gdrive_documents.py`
Main orchestrator that:
- Scans WhatsApp local storage for documents
- Validates and deduplicates files using checksums
- Creates compressed daily archives (100 MB caps)
- Uploads archives to Google Drive
- Tracks sync state to avoid re-processing

### `daily_sizes_report.py`
Monitors storage usage:
- Calculates cumulative document storage
- Generates daily size snapshots
- Tracks total files synced
- Helps identify sync anomalies

### `rebuild_catalog.py`
Maintains document index:
- Rebuilds complete document catalog
- Logs archive content metadata
- Enables archive search functionality

### `search_archives.py`
Search utility:
- Queries the document catalog
- Helps locate specific files in archives
- Supports pattern matching on filenames

## Configuration

### `title_map.json`
Maps WhatsApp contact/group IDs to readable names:
```json
{
  "120363047234556971@g.us": "Housing Project Group",
  "107456206213140@lid": "John Doe"
}
```

## Requirements

- Python 3.7+
- `google-api-python-client` or `pydrive` for Google Drive API
- WhatsApp data accessible locally (Desktop or file backup)
- Google account with Drive API enabled

## Installation

1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Set up Google Drive API credentials:
   - Create a project in Google Cloud Console
   - Enable the Drive API
   - Create a service account or OAuth2 credentials
   - Place credentials in the project directory
4. Configure `title_map.json` with your contacts

## Usage

### Run the main sync workflow:
```bash
python whatsapp_to_gdrive_documents.py
```

### Generate a daily size report:
```bash
python daily_sizes_report.py
```

### Rebuild the document catalog:
```bash
python rebuild_catalog.py
```

### Search archived documents:
```bash
python search_archives.py "document name pattern"
```

## Environment Variables

Set these before running (or add to `.env`):
```
GDRIVE_FOLDER_ID=<Your Google Drive folder ID>
WHATSAPP_DATA_PATH=<Path to WhatsApp data directory>
GOOGLE_APPLICATION_CREDENTIALS=<Path to credentials JSON>
```

## How It Works

1. **Source Scanning**: Identifies all WhatsApp media storage locations
2. **Document Filtering**: Extracts only relevant file types (office docs, PDFs)
3. **Deduplication**: Uses SHA256 checksums to skip previously synced files
4. **Daily Batching**: Groups documents into 100 MB daily archives
5. **Cloud Upload**: Compresses and uploads to Google Drive
6. **State Tracking**: Records processed checksums to avoid re-processing

## Features

- Respects daily size caps (prevents excessive Drive quota usage)
- Skips large files that exceed maximum limits
- Maintains complete audit trail of synced content
- Recovers gracefully from interrupted syncs
- Supports multiple WhatsApp installations

## Performance Notes

- Initial sync may take time depending on document volume
- Subsequent runs only process new documents
- Daily cap prevents overwhelming Drive quota
- Checksum comparisons are performed locally for speed

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Authentication fails | Verify Google API credentials and permissions |
| Files not syncing | Check WhatsApp data directory path and permissions |
| Duplicate files | Run `rebuild_catalog.py` to resync catalog |
| Storage quota exceeded | Increase DAILY_CAP_BYTES in main script or check Drive storage |

## Limitations

- Only local WhatsApp data is accessible (requires Desktop client or file backup)
- Document types are limited to configured EXTENSIONS
- Cloud storage usage depends on Google Drive quota
- Rate limited by Google Drive API quotas

## Future Enhancements

- Web UI for management and monitoring
- Cloud storage backend options (AWS S3, OneDrive)
- Real-time syncing instead of batch processing
- Advanced search with OCR capabilities
- Automatic cleanup of duplicate archives

## License

This project is provided as-is for personal use.

## Status

**⚠️ Currently Disabled**: This workflow has been disabled to conserve storage space. To re-enable, rename the `.disabled` script files back to `.py` extension.

## Notes

- This is a brilliant project for document backup and organization
- Consider re-enabling if you need to archive WhatsApp documents
- Total downloaded content currently: 43 GB
