# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>

## Program 
## SERVER PROGRAM

```
import socket

s = socket.socket()
s.bind(("localhost", 8081))
s.listen(1)

print("Server running...")

while True:
    c, addr = s.accept()
    request = c.recv(1024).decode()
    print("Request received")

    if "GET" in request:
        f = open("index.html", "r")
        data = f.read()
        f.close()

        response = "HTTP/1.1 200 OK\n\n" + data
        c.send(response.encode())

    elif "POST" in request:
        data = request.split("\n\n")[1]
        f = open("upload.txt", "w")
        f.write(data)
        f.close()

        c.send("HTTP/1.1 200 OK\n\nFile Uploaded".encode())

    c.close()
```

## CLIENT PROGRAM

```
import socket

s = socket.socket()
s.connect(("localhost", 8081))

ch = input("1.Download 2.Upload : ")

if ch == "1":
    req = "GET / HTTP/1.1\nHost: localhost\n\n"
    s.send(req.encode())

    data = s.recv(4096)
    print(data.decode())

else:
    msg = input("Enter data to upload: ")

    req = "POST / HTTP/1.1\nHost: localhost\n\n" + msg
    s.send(req.encode())

    data = s.recv(1024)
    print(data.decode())

s.close()
```
## INDEX HTML

```
<html>
<body>
<h1>Hello World</h1>
<p>File Download Successful</p>
</body>
</html>
```
## OUTPUT

<img width="1917" height="1078" alt="Screenshot 2026-12-01 134548" src="https://github.com/user-attachments/assets/61be6ce8-bd87-4740-95ec-bc1e79154a2c" />

<img width="1917" height="1078" alt="Screenshot 2026-12-01 134531" src="https://github.com/user-attachments/assets/1c5cffac-78d6-444c-b811-11cff2380104" />

## UPLOAD FILE

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/45ec907a-fec7-4368-a6b4-d014235fae8c" />

## Result
Thus the socket for HTTP for web page upload and download created and Executed
