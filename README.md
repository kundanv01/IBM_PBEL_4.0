# IBM_PBEL_4.0_cloud_computing
About My Learning in PBEL cloud computing

This repository contains my hands-on learning and practical work as part of the IBM Cloud Computing program. During this learning journey, I explored different IBM Cloud services and learned how cloud-based technologies can be used to build applications and manage data.

## Technologies & Tools Learned

| S. No. | Technology / Service | Tool Used | Learning / Practical Work |
|:---:|---|---|---|
| 1 | Text-to-Speech (TTS) | IBM Watson & Postman | Converted written text into speech using IBM Watson API. |
| 2 | Speech-to-Text (STT) | IBM Watson & Postman | Converted audio/voice into text using IBM Watson API. |
| 3 | Cloudant Database | IBM Cloudant & Postman | Learned NoSQL database operations, JSON documents, and data management. |
| 4 | API Testing & Integration | Postman | Tested API endpoints and understood request-response handling. |
| 5 | Command-Line Operations | Git Bash | Practiced command-line operations and working with Git. |

### Tools and Platforms Used

| Tool | Purpose |
|---|---|
| IBM Watson | Text-to-Speech and Speech-to-Text services |
| IBM Cloudant | NoSQL cloud database |
| Postman | API testing and sending HTTP requests |
| Git Bash | Command-line operations and Git commands |

# Service 1: Text to Speech

## Overview

The **IBM Watson Text to Speech** service converts written text into natural-sounding speech. It provides speech synthesis capabilities for applications.

This curl-based tutorial demonstrates how to use the IBM Watson Text to Speech API through POST and GET requests to generate audio streams.

**Platform:** IBM Cloud

---

## Step 1: Create an Instance of the Service

1. Visit the IBM Cloud Catalog.
2. Search for **Text to Speech**.
3. Create a Text to Speech service instance.
4. Open the service instance.
5. Navigate to Service Credentials.
6. Copy your **API Key** and **URL**.

---

## Step 2: Synthesize Text in US English

The following command uses the POST `/v1/synthesize` method to convert US English text into audio.

**Voice Used:** `en-US_MichaelV3Voice`

**Audio Format:** WAV

### cURL Command

```bash
curl -X POST -u "apikey:{apikey}" \
--header "Content-Type: application/json" \
--header "Accept: audio/wav" \
--data "{\"text\":\"hello world\"}" \
--output hello_world.wav \
"{url}/v1/synthesize?voice=en-US_MichaelV3Voice"
```

### Command Explanation

| Parameter | Description |
|---|---|
| `-X POST` | Sends a POST request |
| `-u` | Provides API authentication |
| `Content-Type` | Specifies JSON request data |
| `Accept` | Specifies WAV audio output |
| `--data` | Provides the text to convert |
| `--output` | Saves the generated audio file |
| `voice` | Selects the English voice |

---

## Step 3: Execute the Command

1. Open Git Bash.
2. Paste the cURL command.
3. Replace `{apikey}` with your actual IBM Cloud API Key.
4. Replace `{url}` with your service URL.
5. Execute the command.

---

## Step 4: Output

After successful execution, the generated speech audio will be saved as:

`hello_world.wav`

You can open the WAV file and listen to the synthesized speech.

---

## Learning Outcomes

- Learned how IBM Watson Text to Speech works.
- Understood API authentication using API Keys.
- Practiced sending POST requests using cURL.
- Learned how to convert text into speech.
- Generated and downloaded an audio file in WAV format.

---

**Technology Used:** IBM Cloud | IBM Watson TTS | cURL | Git Bash


