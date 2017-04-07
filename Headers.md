Headers are the first 3 bytes sent in a Networked Message.

# First Byte Headers
## 50
Create an object

## 40
Change the scene

## 41
Receive a scene change

## 20
Represents an ASCII string being sent.

## 21
Represents an ASCII string command being sent.

## 9
Represents an ID being sent.

## 4
Represents an ASCII string command response.

## 5
Represents a invalid request

## 6
Represents a failure request

## 12
Represents generic bytes being sent.

## 14
Represents the user sync being sent. (List of NetworkPlayers)

## 0
Represents a custom message.

## 1
Represents Server Data being sent.

## 2
Represents Server Data being received.

# Second Byte Send Headers

## 2
Send a message to all clients

## [userId]
Send a message to a specific client

# Third byte From Code

## 0
Server

## [userId]
From the user with this id.

# Fourth Custom Code
Custom codes are used by you for any of your needs.