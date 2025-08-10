# Memories Thumbnail Generator

This project contains a Cloud Run Function that automatically generates 64x64 thumbnails from images uploaded to a Google Cloud Storage bucket.

## Overview

- Cloud Run function written in Node.js 22.
- Listens to Cloud Storage bucket events (object finalized).
- Uses `sharp` to resize images (PNG, JPG, JPEG) to 64x64 thumbnails.
- Publishes thumbnail creation messages to a Pub/Sub topic.
- Deploys as a 2nd generation Cloud Function with Cloud Storage trigger.

## Files

- `index.js` — Main function code using Google Cloud Functions Framework.
- `package.json` — Node.js dependencies and runtime configuration.
- `README.md` — This file.

## Deployment Instructions

1. Enable required Google Cloud APIs:

```bash
gcloud services enable \
  artifactregistry.googleapis.com \
  cloudbuild.googleapis.com \
  eventarc.googleapis.com \
  pubsub.googleapis.com \
  run.googleapis.com \
  storage.googleapis.com


Deploy the Cloud Run Function (replace bucket name and project ID as needed):

gcloud functions deploy memories-thumbnail-generator \
  --gen2 \
  --runtime=nodejs22 \
  --region=us-central1 \
  --entry-point=memories-thumbnail-generator \
  --trigger-event-filters="type=google.cloud.storage.object.v1.finalized" \
  --trigger-event-filters="bucket=YOUR_BUCKET_NAME" \
  --source=. \
  --allow-unauthenticated
Upload images to the configured Cloud Storage bucket. The function automatically generates thumbnails.

Testing
Upload a PNG or JPG image to the configured Cloud Storage bucket.

Check the bucket for a generated thumbnail file with _64x64_thumbnail appended to the filename.

Troubleshooting
Make sure service accounts have the required roles:

Eventarc Service Agent

Eventarc Event Receiver

Pub/Sub Publisher

Storage Admin

Wait a few minutes if permissions changes don’t take effect immediately.


Check Cloud Function logs via:

gcloud functions logs read memories-thumbnail-generator --gen2 --region=us-central1


License
This project is provided as-is under the MIT License.

Created as part of a Google Cloud training project.


