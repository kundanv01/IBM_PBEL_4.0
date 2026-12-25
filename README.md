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

# Service 2: Speech to Text

## 1. Overview

The IBM Watson Speech to Text service converts spoken audio into written text using advanced speech recognition technology.

It allows applications to recognize human speech and generate text transcripts from audio files. IBM Watson processes the uploaded audio and returns the recognized speech in JSON format.

**Platform:** IBM Cloud  
**Service:** IBM Watson Speech to Text  
**Audio Format:** FLAC (.flac)  
**Tools Used:** Git Bash, cURL

---

## 2. Create an Instance of the Service

Follow these steps to create an IBM Watson Speech to Text service instance:

1. Visit the IBM Cloud Catalog.
2. Search for Speech to Text.
3. Select the IBM Watson Speech to Text service.
4. Create a service instance.
5. Open the created service.
6. Navigate to Service Credentials.
7. Copy the API Key and Service URL.

---

## 3. Prepare an Audio File

Before sending a request, prepare an audio file that contains spoken words.

**Input File:** `audio-file.flac`

**Audio Format:** FLAC

The audio file should contain clear speech to achieve better transcription results.

Keep the audio file in your Git Bash working directory.

---

## 4. Convert Speech into Text

The following cURL command uses the POST `/v1/recognize` API method to upload an audio file and convert spoken words into written text.

**Language Model:** en-US  
**Input Format:** audio/flac

### cURL Command

```bash
curl -X POST -u "apikey:{apikey}" \
--header "Content-Type: audio/flac" \
--data-binary @{path_to_file}audio-file.flac \
"{url}/v1/recognize"
```

---

## 5. Execute the Command Using Git Bash

Follow these steps to execute the API request:

1. Open Git Bash.
2. Navigate to the folder containing your FLAC audio file.
3. Copy the above cURL command.
4. Replace `{apikey}` with your actual IBM Cloud API Key.
5. Replace `{url}` with your Speech to Text service URL.
6. Execute the command.
7. Wait for IBM Watson to process the audio file.

---

## 6. Understanding the JSON Response

After successful execution, IBM Watson returns the recognized speech in JSON format.

### Sample JSON Response

```json
{
  "result_index": 0,
  "results": [
    {
      "alternatives": [
        {
          "transcript": "Hello world",
          "confidence": 0.96
        }
      ],
      "final": true
    }
  ]
}
```

### Response Explanation

| Parameter | Description |
|---|---|
| `result_index` | Indicates the result index |
| `results` | Contains speech recognition results |
| `alternatives` | Contains possible transcription results |
| `transcript` | Displays the recognized text |
| `confidence` | Indicates the confidence score |
| `final` | Indicates whether the result is final |

---

## 7. cURL Command Explanation

| Parameter | Description |
|---|---|
| `-X POST` | Sends a POST request |
| `-u` | Provides API authentication |
| `Content-Type` | Specifies the audio file format |
| `audio/flac` | Indicates FLAC audio input |
| `--data-binary` | Uploads the audio file |
| `audio-file.flac` | Input audio file |
| `/v1/recognize` | Speech recognition API endpoint |
| `model=en-US` | Selects the US English speech recognition model |

---

## 8. Learning Outcomes

After completing this practical, I learned:

- How IBM Watson Speech to Text works.
- How to create a Speech to Text service instance on IBM Cloud.
- How to authenticate API requests using API Keys.
- How to upload FLAC audio files using cURL.
- How to execute POST requests through Git Bash.
- How to convert spoken words into written text.
- How to understand and interpret JSON API responses.

---

## 9. Technologies and Tools Used

| Technology / Tool | Purpose |
|---|---|
| IBM Cloud | Cloud computing platform |
| IBM Watson Speech to Text | Speech recognition service |
| Git Bash | Executing cURL commands |
| cURL | Sending API requests |
| FLAC | Audio input format |
| JSON | Receiving transcription results |

---

## 10. Conclusion

IBM Watson Speech to Text provides an effective way to convert audio into written text using cloud-based speech recognition.

Through this practical, I learned how to create a service instance, configure API credentials, upload FLAC audio files, execute API requests using Git Bash, and retrieve recognized text in JSON format.

**Reference:** [IBM Watson Speech to Text Documentation](https://cloud.ibm.com/docs/speech-to-text)
