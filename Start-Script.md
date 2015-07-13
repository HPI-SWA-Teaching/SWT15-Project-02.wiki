# Start Script

Execute the following code (e.g. in the Workspace) to start a Log Bot:

new start script:

`bot := InterpreterBot startWithServer: 'chat.freenode.net' port: 6666 nick: 'InterpreterBot' channel: '#squirc'.`

`bot enableFloodProtectionWaiting.`

`"If you want to use time-to-live:"`

`[`
`(Delay forSeconds: 120) wait.`
`bot disconnect.`
`] fork. `

old start script:

`| bot con conProf conProfServer |`

`conProfServer := IRCServer new.`
`conProfServer`
    `address: 'chat.freenode.net';`
    `port: 6666.conProf := IRCConnectionProfile new.`

`conProf`
    `name: 'SquLogBot';`
    `fullName: 'SquLogBot';`
    `userName: 'SquLogBot';`
    `server: conProfServer;`
    `nick: 'SquLogBot'.`

`con := IRCConnection initializeHeadless.`
`World startStepping: con.`
`con loadProfile: conProf.`

`bot := LogBot new.`
`bot`
    `connection: con;`
    `addChannel: '#squirc';`
`connectAndJoin.`

`[(Delay forSeconds: 120) wait.`
`bot disconnect.] fork. `