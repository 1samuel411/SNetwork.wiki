Headers are the first 3 bytes sent in a Networked Message.

# First Byte Headers
## 20
Represents an ASCII string being sent.

## 21
Represents an ASCII string command being sent.

## 4
Represents an ASCII string command response.

## 12
Represents generic bytes being sent.

## 14
Represents the user sync being sent. (List of NetworkPlayers)

## 0
Represents a custom message.

# Second Byte Send Headers
## 1 
Sends a message to only the server

## 2
Send a message to all clients

## 3
Send a message to server + client

## [userId]
Send a message to a specific client


# Custom Code
Custom codes are used by you for any of your needs.