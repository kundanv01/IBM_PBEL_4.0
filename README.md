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

service :1  Text to Speech

The IBM Watson® Text to Speech service converts written text to natural-sounding speech to provide speech-synthesis capabilities for applications. This curl-based tutorial can help you get started quickly with the service. The examples show you how to call the service's POST and GET /v1/synthesize methods to request an audio stream.

*IBM Cloud

Create an instance of the service:

Go to the Text to Speech(opens in a new tab) page in the IBM Cloud catalog.
Sign up for a free IBM Cloud account or log in.

Then click in the TTS service and copy the API KEY and URL from the service credentials.


Step 1: Synthesize text in US English

The following command use the POST /v1/synthesize method to synthesize US English input to audio. The request uses the voice en-US_MichaelV3Voice. It produces audio in the WAV format.

* Now in GITBASH
IBM Cloud

Replace {apikey} and {url} with your API key and URL.
$ curl -X POST --header "Authorization: Bearer {token}" --header "Content-Type: application/json" --header "Accept: audio/wav" --data "{\"text\":\"hello world\"}" --output hello_world.wav "{url}/v1/synthesize?voice=en-US_MichaelV3Voice"

Step 2: Use a different voice and audio format

The following command again uses the POST /v1/synthesize method to synthesize the same US English input to audio. But this request uses the voice en-US_AllisonV3Voice and explicitly requests audio in the default Ogg format.
Issue the following command to synthesize the string "hello world" but with a different voice. The request produces an Ogg file that is named hello_world.ogg.

Replace {apikey} and {url} with your API key and URL.

$ curl -X POST -u "apikey:{apikey}" --header "Content-Type: application/json" --data "{\"text\":\"hello world\"}" --output hello_world.ogg "{url}/v1/synthesize?voice=en-US_AllisonV3Voice"
Replace {apikey} and {url} with your API key and URL.

