[[Home]] · [[Features]] · Archive Browser

# Feature: Archive Browser

**Status:** Implemented | **Module:** `js/app.js` | **Category:** UI & Settings

## Overview

Navigation system for accessing previous deployed versions of the application. Discovers archive directories dynamically via Apache auto-index and presents them as links.

## User-Facing Behaviour

- "Archive" button in the footer area
- Opens a list of available archived versions
- Click a version to navigate to that deployment
- Can navigate to sibling archives or back to the current version

## Technical Details

### Archive Discovery

The archive system works by scanning Apache-style directory listings:

1. Fetches the parent directory URL
2. Parses the HTML auto-index for subdirectory links
3. Filters for directories that look like archive versions
4. Displays as a clickable list

### Discovery Logic

```javascript
// Scan parent directory for sibling directories
fetch('../')
  .then(html => parseDirectoryListing(html))
  .then(dirs => renderArchiveMenu(dirs))
```

### URL Structure

Assumes a deployment structure like:
```
/chess/           ← current version
/chess-v1/        ← archive v1
/chess-v2/        ← archive v2
```

Or:
```
/archive/2024-01/ ← January 2024 archive
/archive/2024-02/ ← February 2024 archive
```

### Limitations

- Only works when deployed behind Apache with auto-index enabled
- Does not work in development (localhost without directory listing)
- Requires the server to expose directory listings

## Integration

- **`js/app.js`** — archive menu discovery and rendering
- **`index.html`** — archive button in footer
