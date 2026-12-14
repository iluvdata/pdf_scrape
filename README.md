<picture>
      <source style="width: 50%; height: auto;" media="(prefers-color-scheme: dark)" srcset="https://github.com/iluvdata/pdf_scrape/blob/e5d3f28922f42cd0424766cb7d22c7656a406f7b/custom_components/pdf_scrape/brand/dark_logo.png">
      <source style="width: 50%; height: auto;" media="(prefers-color-scheme: light)" srcset="https://github.com/iluvdata/pdf_scrape/blob/e5d3f28922f42cd0424766cb7d22c7656a406f7b/custom_components/pdf_scrape/brand/logo.png">
      <img style="width: 50%; height: auto;" alt="PDFSCrape" src="https://github.com/iluvdata/pdf_scrape/blob/fc9c69a6df0a1eee890dd04aee880677aa7d6607/custom_components/pdf_scrape/brand/logo_web.png">
</picture>


![GitHub Release](https://img.shields.io/github/v/release/iluvdata/pdf_scrape?style=for-the-badge)
![Dynamic JSON Badge](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Filuvdata%2Fpdf_scrape%2Frefs%2Fheads%2Fmain%2Fcustom_components%2Fpdf_scrape%2Fmanifest.json&query=%24.version&prefix=v&label=dev-version&labelColor=orange&style=for-the-badge)
![Dynamic JSON Badge](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Filuvdata%2Fpdf_scrape%2Frefs%2Fheads%2Fmain%2Fhacs.json&query=%24.homeassistant&style=for-the-badge&logo=homeassistant&label=min%20version&labelColor=white)


A custom Home Assistant integration that scrapes text pdf files from the web, a local file, or via upload in the configuration entry process or via a service.  The integration uses combination of regex and [templates](https://www.home-assistant.io/docs/configuration/templating/) it creates sensors that are then updated using polling.

Configuration via Homeassistant UI.

## Requirements

![Dynamic JSON Badge](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Filuvdata%2Fpdf_scrape%2Frefs%2Fheads%2Fmain%2Fhacs.json&query=%24.homeassistant&prefix=%E2%89%A5&label=Home%20Assistant&labelColor=blue&color=orange)


## Installation with Home Assistant Marketplace


[![Open your Home Assistant instance and open a repository inside the Home Assistant Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?category=custom_respository&owner=iluvdata&repository=pdf_scrape)

## Manual Installation

Copy the `pdf_scrape` directory to the `custom_components` directory of your Homeassistant Instance.

## Configuration

### Configure a PDF

Add the integration to Home Assistant:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=pdf_scrape)

#### Select PDF source

Pick from the menu one of HTTP/HTTPS, Local, or Upload.

You should be prompted enter a name (optional), url/path/file upload (required), and the polling interval (minimum 30s for HTTP/HTTPS only).  Long intervals for HTTP/HTTPS sources are recommended as pdf files tend to be static and you don't want to be blocked for too frequent of requests or overburden your system with unnecessary downloads or updates.

#### Devices and Entities

Each pdf will create a Device that will be listed under "Devices that don't belong to a sub-entry" with a timestamp sensor "Last Modified" containing the date of the last updated of the PDF document.  The source of this data will be contained in an attribute `source_of_date` along with a MD5 checksum (`MD5_checksum`).  The source of this date (listed in priority):

1. PDF Metadata (last modified date)
2. HTTP Server Response Header (`last-modified`) or the file's `mtime` (local files only)
3. Initial load time if the above were missing
4. Changes in the document MD5 checksum (subsequent updates of the document)

#### Configure additional PDFs

Click "Add Service" in the integration's configuration screen.

### Configure a sensor

Go to the integation's dashboard.

[![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=pdf_scrape)

Click on the three dots to the right of your integation's entry name.  On the menu click "+ Add Search Target" to start the configuration flow for the search target.  This should be intuitive.

This will create a subentry under the PDF configuration entry for the individual sensor that you've created.

## Upload PDF Action (Uploaded PDF Only)

Uploads pdfs can be update via the `pdf_scrape.upload_pdf` action by specifying the following fields:

| Field Name | Description |
|------------|--------------|
| `config_entry_id` | `str` the entry ID of the targeted configuration entry to update.  An integration selector will be shown in the UI|
| `device_id` | `str` of the device ID of the target PDF (if using the UI this will be the target) |
| `file` | File to upload (will have a file selector in the UI).  TODO: create documentation how to do this outside of Home Assistant (via the API).

> [!NOTE]
> Either `config_entry_id` or `device_id` is required in service calls (both can be supplied but at least one is required).
