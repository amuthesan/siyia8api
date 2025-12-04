# Web API (HTTP) Reference

**Base URL:** `http://192.168.144.25:82`

Used for downloading media files. All requests are GET.

## Endpoints

### `/api/v1/getdirectories`

List folders.

- **Params (JSON):** `{"media_type": 0}`
    - `0`: Image
    - `1`: Video
- **Response Example:**
    ```json
    {
        "data": {
            "directories": [
                {
                    "name": "20231010",
                    "path": "photo/20231010"
                }
            ]
        }
    }
    ```

### `/api/v1/getmediacount`

Count total files.

- **Params (JSON):** `{"media_type": 0, "path": ""}`
    - `path` is optional.
- **Response Example:**
    ```json
    {
        "data": {
            "count": 20
        }
    }
    ```

### `/api/v1/getmedialist`

Get file list with Download URLs. Pagination required.

- **Params (JSON):** `{"media_type": 0, "path": "dir_path", "start": 0, "count": 10}`
- **Response Example:**
    ```json
    {
        "data": {
            "list": [
                {
                    "name": "a.jpg",
                    "url": "http://.../a.jpg"
                }
            ]
        }
    }
    ```

## Download Logic

1. **Poll Directories:** Call `getdirectories` to find the latest folder.
2. **List Files:** Call `getmedialist` on that folder.
3. **Download:** Use the `url` field from the JSON response to download the file using standard HTTP GET.
