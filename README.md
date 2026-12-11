# 3c.CREATION FOR FILE TRANSFER USING TCP SOCKETS
## AIM
To write a python program for creating File Transfer using TCP Sockets Links
## ALGORITHM:
1. Import the necessary python modules.
2. Create a socket connection using socket module.
3. Send the message to write into the file to the client file.
4. Open the file and then send it to the client in byte format.
5. In the client side receive the file from server and then write the content into it.
## PROGRAM
```
server
import socket
server=socket.socket()
server.bind(("127.0.0.1",5555))
server.listen(1)
print("Server waiting for connection...")
client,addr=server.accept()
print("Connected to:",addr)
filename=input("Enter file name to send: ")
with open(filename,"rb") as file:
    data=file.read()
    client.send(data)
print("File sent successfully")
client.close()
server.close()

client
import socket
client=socket.socket()
client.connect(("127.0.0.1",5555))
save_name=input("Enter name to save file: ")
data=client.recv(1000000)
with open(save_name,"wb") as file:
    file.write(data)
print("File received successfully")
client.close()
```
## OUPUT
<img width="1493" height="957" alt="Screenshot 2026-11-21 210814" src="https://github.com/user-attachments/assets/faea76bb-0089-42fd-9ee2-4cbdff62de23" />
<img width="1410" height="355" alt="Screenshot 2026-12-02 212920" src="https://github.com/user-attachments/assets/f7ef13af-0c10-40ca-b193-b32aa3f4871e" />
## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
