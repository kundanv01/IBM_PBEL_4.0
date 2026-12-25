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

## 9. Conclusion

IBM Watson Speech to Text provides an effective way to convert audio into written text using cloud-based speech recognition.

Through this practical, I learned how to create a service instance, configure API credentials, upload FLAC audio files, execute API requests using Git Bash, and retrieve recognized text in JSON format.

**Reference:** [IBM Watson Speech to Text Documentation](https://cloud.ibm.com/docs/speech-to-text)



# Service 3: IBM Cloudant Using Postman

## 1. Introduction

IBM Cloudant is a fully managed NoSQL database service provided by IBM Cloud. It stores data in JSON document format and allows users to perform database operations through HTTP REST APIs.

In this practical, I learned how to connect IBM Cloudant with Postman and perform database operations such as Create, Read, Update, and Delete (CRUD).

## 2. Tools and Technologies Used

| Tool         | Purpose                                      |
| ------------ | -------------------------------------------- |
| IBM Cloud    | To create and manage the Cloudant service    |
| IBM Cloudant | To store and manage JSON documents           |
| Postman      | To send HTTP requests and test Cloudant APIs |
| JSON         | To represent and exchange data               |

## 3. Creating Cloudant Service on IBM Cloud

1. Login to the IBM Cloud account.
2. Open the IBM Cloud Catalog.
3. Search for IBM Cloudant.
4. Select the Cloudant service.
5. Create a Cloudant service instance.
6. Open the service dashboard.
7. Navigate to Service Credentials.
8. Generate or view the service credentials.
9. Copy the Cloudant URL, username, and password/API credentials required for authentication.

## 4. Connecting Cloudant with Postman

1. Open Postman.
2. Create a new HTTP request.
3. Select the required HTTP method.
4. Enter the Cloudant service URL.
5. Open the Authorization tab.
6. Select Basic Auth.
7. Enter the Cloudant username and password from the service credentials.
8. Click Send to execute the request.

## 5. Creating a Database

To create a database, use the PUT method in Postman.

**Request Method:** PUT

**Request URL:**

```http
https://<cloudant-url>/<database-name>
```

**Example:**

```http
https://<your-cloudant-url>/studentdb
```

**Expected Response:**

```json
{
    "ok": true
}
```

This request creates a new database named studentdb.

## 6. Creating a Document

To insert a new JSON document into the database, use the POST method.

**Request Method:** POST

**Request URL:**

```http
https://<your-cloudant-url>/studentdb
```

**Headers:**

```http
Content-Type: application/json
```

**Body (Select raw and JSON in Postman):**

```json
{
    "name": "Kundan",
    "course": "Computer Science",
    "semester": 5,
    "college": "AKTU"
}
```

**Expected Response:**

```json
{
    "ok": true,
    "id": "generated_document_id",
    "rev": "1-generated_revision"
}
```

The document is successfully stored in the Cloudant database.

## 7. Reading a Document

To retrieve a particular document, use the GET method.

**Request Method:** GET

**Request URL:**

```http
https://<your-cloudant-url>/studentdb/<document-id>
```

This request retrieves the stored JSON document using its document ID.

## 8. Updating a Document

To update an existing document, use the PUT method.

**Request Method:** PUT

**Request URL:**

```http
https://<your-cloudant-url>/studentdb/<document-id>
```

**Body (raw JSON):**

```json
{
    "_id": "<document-id>",
    "_rev": "<latest-revision-id>",
    "name": "Kundan",
    "course": "Computer Science",
    "semester": 6,
    "college": "Engineering College"
}
```

The latest revision ID (\_rev) is required to update an existing document.

## 9. Deleting a Document

To delete a document, use the DELETE method.

**Request Method:** DELETE

**Request URL:**

```http
https://<your-cloudant-url>/studentdb/<document-id>?rev=<latest-revision-id>
```

This request deletes the specified document using its document ID and latest revision ID.

##IBM Cloudant with Postman – Workflow Diagram
     IBM CLOUD
         |
         ▼
  CLOUDANT SERVICE
         |
         ▼
 SERVICE CREDENTIALS
         |
         ▼
      POSTMAN
         |
         ▼
  BASIC AUTHENTICATION
         |
         ▼
   CLOUDANT DATABASE
         |
         ▼
    CRUD OPERATIONS
         |
    ┌────┼────┬────┐
    ▼    ▼    ▼    ▼
  CREATE READ UPDATE DELETE
         |
         ▼
    JSON DOCUMENTS
         |
         ▼
    SUCCESSFUL RESULT

## 10. Learning Outcomes

- Learned how to create an IBM Cloudant service instance.
- Understood NoSQL databases and JSON document storage.
- Learned how to connect IBM Cloudant with Postman.
- Practiced sending HTTP GET, POST, PUT, and DELETE requests.
- Learned how to create databases and manage JSON documents.
- Understood REST API communication and Basic Authentication.

## 11. Conclusion

Through this practical, I gained hands-on experience with IBM Cloudant and Postman. I learned how to connect a cloud-based NoSQL database with an API testing tool and perform CRUD operations using HTTP methods. This practical helped me understand cloud database management, REST APIs, and JSON-based data storage.

