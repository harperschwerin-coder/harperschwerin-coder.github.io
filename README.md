<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Live Camera Sharing</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin: 0;
            padding: 20px;
        }
        video {
            width: 45%;
            margin: 10px;
            border: 2px solid #ccc;
        }
        #localVideo {
            border: 2px solid green;
        }
    </style>
</head>
<body>
    <h1>Live Camera Sharing</h1>
    <button id="startButton">Start Camera</button>
    <div>
        <video id="localVideo" autoplay muted></video>
        <video id="remoteVideo" autoplay></video>
    </div>
    <script>
        const startButton = document.getElementById('startButton');
        const localVideo = document.getElementById('localVideo');
        const remoteVideo = document.getElementById('remoteVideo');
        let localStream;
        let remoteStream;

        startButton.onclick = async () => {
            localStream = await navigator.mediaDevices.getUserMedia({ video: true });
            localVideo.srcObject = localStream;

            // Simulating remote stream for demonstration purposes
            remoteStream = new MediaStream();
            remoteVideo.srcObject = remoteStream;

            // Here you would typically connect to a signaling server to share streams
        };
    </script>
</body>
</html>
