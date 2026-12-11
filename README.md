# Windows .NET ID OCR starter: Student ID Verification

> Check that a student using campus services is the enrolled person.

**Engine:** Document service, port 8082  
**Deployment:** On-premise Windows  
**Language:** C#  
**SDK repo:** [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows)

## About the use case

Campus systems use the check for library, lab and exam access. Limit results to the access decision.

## Files

- `Program.cs`
- `DocumentClient.cs`
- `StudentId.csproj`

## Run it

1. Start the document service on port 8082 and activate it.
2. Run `dotnet run`.
3. Open the frontend page on the port shown in the console.

## How it works

```
Browser  ->  Backend (C#, :8000)  ->  FaceOnLive service (:8082)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Troubleshooting

- **`errorCode` not 0.** Check the status codes. `LICENSE_*` codes mean re-activate with a valid key.
- **Poor reads.** Use flat, evenly lit documents and test only with samples you have permission to use.

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8082` | Address of the on-premise service |
| `SdkService:BaseUrl` | `http://127.0.0.1:8082` | Service address in `appsettings.json` |

## Feedback

Found something off? Open an issue here. Engine questions belong in [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows).
