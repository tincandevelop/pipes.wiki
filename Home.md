Welcome to the pipes wiki!

## Creating a pipe
> First you must create a pipe variable using the `pipe()` function e.g.
>
> `pipe myPipe = pipe(); `
>
> Then you will need to initialize your pipe using the `pipe.connect()` function; this accepts 2 arguments: the first an `enum`, with value `client` or `server` depending on which you want to create; the second an `std::string`, the name of the address of the pipe file.
>
> `myPipe.connect(server, "\\\\.\\pipe\\myPipeName");`   

## Sending a message
> This can be done using the `sendMessage()` function ; this accepts 1 argument, an `std::string`, this is the message string you want to send.
>
> `myPipe.sendMessage("My message here!");`
#### Note:
> `sendMessage()` can only be called after `connect()` has been run and returned the value of `true`. 

## Receiving a message 