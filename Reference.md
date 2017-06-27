## MessengerBot Class

* [MessengerBot (constructor)](#messengerbot-constructor)
* [MessengerBot#on](#messengerboton)
* [MessengerBot#use](#messengerbotuse)
* [MessengerBot#reply](#messengerbotreply)
* [MessengerBot#chat](#messengerbotchat)
* [MessengerBot#start](#messengerbotstart)

### MessengerBot (constructor)

Create a new `Vott` class. Takes a `config` object as a parameter.

#### Syntax:
```js
new MessengerBot(config)
```

#### Parameters:

**config** `{Object}`  
Contains the [configuration options](#configuration-options) for created `MessengerBot` instance.

#### Configuration options:

| option | type(s) | description | defaults |
| ------ | :-----: | ----------- | -------- |
| `page_access_token` | String or Object | The page(s) access token ([learn more](*)) | none (**required**)
| `verify_token` | String | Your verify token; used to prove the authenticity of your webhook endpoint | none (**required**)
| `endpoint` | String | The endpoint where you will receive webhooks from Facebook | `'/facebook/receive'`
| `port` | Number | The port where your server will listen for connections | `8080`
| `autostart` | Boolean | Determines whether the bot starts automatically or not | `true`
| `tick_interval` | Number | Time interval (in miliseconds) between messages | `1000`
| `max_thread_age` | Number | Maximum age per thread (in miliseconds) | `1800000`

#### Quick Example:
```js
const MessengerBot = require('vott-messenger')

const bot = new MessengerBot({
  page_access_token: 'ABC123',
  verify_token: 'DEF123',
  endpoint: '/facebook/receive',
  port: 8080,
  autostart: true,
  tick_interval: 1000,
  max_thread_age: 1800000
})
```

### MessengerBot#on

Handle event with of the type `eventType`

#### Syntax:
```js
bot.on(eventType, callback)
```
#### Parameters:

**eventType** `{String}`  
The name of the event to handle.

**callback** `{Function}`  
  The function to be executed when the event of the type `eventType` is received.  
  It should take the following two arguments:
  
  1. **bot** `{MessengerBot Object}`  
    A reference to the bot instance.

  2. **event** `{Object}`  
    The object of the received event.

#### Quick Example:
```js
bot.on('message_received', (bot, event) => {
  // do stuff here
  // e.g.: bot.reply(event, 'Hi!')
})
```

### MessengerBot#use

Add middleware to a specific event type.

#### Syntax:
```js
bot.use(eventType, callback1 [, callback2, ..., callbackN])
```

#### Parameters:

**eventType** `{String}`  
Type of event hook.

**callback1 ... callbackN** `{Function}`  
  Middleware function(s) to be executed before continuing the event flow. Callbacks should take the following three arguments:

  1. **bot** `{MessengerBot Object}`  
    A reference to the bot instance.

  2. **event** `{Object}`  
    The object of the intercepted event.

  3. **next** `{Function}`  
    The function that should be called to continue the event flow.

#### Quick Example:
```js
bot.use('inbound', (bot, event, next) => {
  /* do stuff with event or bot */
  next()
})

bot.use('outbound', (bot, event, next) => {
  /* do stuff with event or bot */
  next()
})

bot.use('message_received', (bot, event, next) => {
  /* do stuff with event or bot */
  next()
})
```

### MessengerBot#reply

Given an `event` (message), send a `message` reply to the user.

#### Syntax:
```js
bot.reply(event, message)
```

#### Parameters:

**event** `{Object}`  
The source event (contains the `user` to reply to).

**message** `{Object}` | `{String}`  
The message to be sent back to the user who sent the message. If `message` is a string, it will be converted to an object as follows:  
```js
bot.reply(event, 'Your string goes here.')
/* turns the message into: */
{
  text: 'Your string goes here.'
}
```

#### Quick Example:
```js
bot.on('message_received', (bot, event, next) => {
  bot.reply(event, 'Hi!')
})
```

### MessengerBot#chat

Given an `event` (message), start a conversation with `event.user`

#### Syntax:
```js
bot.chat(event, callback)
```

#### Parameters:

**event** `{Object}`  
The source event (contains the `user` to start a conversation with).

**callback** `{Function}`  
  The function that handles the conversation flow. Takes one argument:

  1. **chat** `{Conversation Object}`  
    A reference to the conversation instance. Use this to control the conversation flow. [Read more.](#)

### MessengerBot#start

Starts the bot.

*Note: Your bot starts automatically unless you set the configuration option `config.autostart` to `false`*

#### Syntax:
```js
bot.start()
```
