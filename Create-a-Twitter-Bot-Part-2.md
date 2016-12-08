# Create a Simple Twitter Bot with Node.js Part2

![Image](images/1-c19BGyJS9_XZ-qo4O8H65Q.jpeg)

If you have followed my last tutorial on [_Creating a Simple Twitter Bot with Node.js Part 1_](https://community.risingstack.com/node-js-twitter-bot-tutorial/) you verily have the idea of setting up a Twitter Web Application from your Twitter account, a simple Twitter Bot that retweets based on a query and favorites tweets using Twitter API.

This part 2 is an extension of the aforementioned tutorial and in this we will continue to extend our Twitter Bot by adding a functionality that will tweet back to any Twitter user who follows our bot.

Before starting this, make sure your directory structure includes:
- `package.json` (configuration file for our Nodejs application)
- `config.js` (configuration file of our Twitter application that contain both consumer and access key & tokens)
- `bot.js` (our main application file)

The representation would be:
```
root/project-name  
|- bot.js
|- config.js
|- package.json
```

You can have a look at a complete [`bot.js`](https://gist.github.com/amandeepmittal/56806eb3e6d5fb6f103f430c35c87491) file from [Part 1 of this tutorial](https://community.risingstack.com/node-js-twitter-bot-tutorial/).

Also, make sure you have the following pre-requisite installed using `npm`:
- [twit](https://www.npmjs.com/search?q=twit)

We are ready to go.

## Building the Bot
After setting up are dependencies and loading/requiring configuration related to our application, we are going to develop a functionality that is going to tweet back to a Twitter user who follows the Bot's Twitter Handler.

I am going to refer this functionality as Follow Bot for the sake of simplicity.

We are using to use [Twitter's _Streaming API_](https://dev.twitter.com/streaming/overview) to interact with User. First, we have to setup a stream, fortunately, our 3rd party npm dependency `twit` provides an API function `.stream()` to do this task.

```js
// Use Streams API for interacting with a USER
// set up a user stream

var stream = Twitter.stream('user');
```

`.stream()` keeps the connection alive, and returns an [`EventEmitter`](https://nodejs.org/api/events.html).

`twit`provides a list of stream events to listen on, such as 'follow', 'unfollow', 'favorite', 'unfavorite' etc. For our task, we are interested in the _follow_ event, however the basic syntax is similar for every event.

```js
// when someone follows
stream.on('follow', followed);
```

When a user follows our Twitter Bot, the `follow` event will trigger the callback associated with it, in our case `followed`.

```js
// ...trigger the callback
function followed(event) {
    console.log('Follow Event is running');
    //get user's twitter handler (screen name)
    var name = event.source.name,
    var screenName = event.source.screen_name;
    // function that replies back to the user who followed
    tweetNow('@' + screenName + ' Thank you for the follow up.');
}
```

In `followed` callback, we pass an argument `event` which gets the twitter handler and the screen name of the user. In the last line of the above snippet we invoke a `tweetnow()` function that replies back to the user who followed our bot.

`tweetnow()` function takes a text string as an argument and update our bot's status or in other terms _tweets_ by using `.post()` function provided by `twit` API use POST Twitter API endpoint: `statuses/update`. This endpoint gets called whenever you tweet from your Twitter account. If you noticed in [tutorial one](https://community.risingstack.com/node-js-twitter-bot-tutorial/), when retweeting or favorting a tweet, we used `.post()` to action and update our status.

```js
function tweetNow(tweetTxt) {
    var tweet = {
        status: tweetTxt
    }
    Twitter.post('statuses/update', tweet, function(err, data, response) {
      if(err){
        console.log("Error in Replying");
      }
      else{
        console.log("Gratitude shown successfully");
      }
    });
}
```

Unlike our previous bots, we don't need a JavaScript Timer function this time since we are using _Streaming API_ which helps in keeping the connection alive.

**You can refer to the complete code of Follow Bot:**

```js
// Use Streams API for interacting with a USER ==========
// set up a user stream

var stream = Twitter.stream('user');

// FOLLOW-Reply BOT ===========================

// when someone follows
stream.on('follow', followed);

// ...trigger the callback
function followed(event) {
  console.log('Follow Event is running');
  //get their twitter handler (screen name)
  var
    name = event.source.name,
    screenName = event.source.screen_name;
  // function that replies back to the user who followed
  tweetNow('@' + screenName + ' Thank you for the follow up.');
}

// function definition to tweet back to user who followed
function tweetNow(tweetTxt) {
  var tweet = {
      status: tweetTxt
  }
  Twitter.post('statuses/update', tweet, function(err, data, response) {
    if(err){
      console.log("Error in Replying");
    }
    else{
      console.log("Gratitude shown successfully");
    }
  });
}
```

## Usage
To run this bot, go to your terminal:

`$node bot.js`

To avoid this monotonous process you can use `npm` scripts or `nodemon`. You can also deploy this app on `Heroku` for a continuous deployment.

If you are planning to deploy on [`Heroku`](http://heroku.com), for that please make sure to include a `Procfile` in the root of your directory structure and add the following to the file:

`worker: node bot.js`

If you are using `npm scripts`, make sure you have edit the `scripts` attribute in `package.json` file:

```json
{
  "scripts": {    
    "start": "node bot.js",  
  }
}
```

Then to run from terminal:

`$ npm start`

---

I would suggest you to do smart things with you Twitter Bot. Go and refer [twit documentation](https://www.npmjs.com/package/twit) for other RESTful API methods and Streaming API events to manipulate Twitter API endpoints to do smart stuff.

The sole purpose of Bot as a web application, I find and enjoy, is automation. For example, when I created my first Twitter Bot [@nodejstweets](https://twitter.com/nodejstweet) who brings me the articles/tutorials and some amazing tweets based on Nodejs and its scions, the whole idea was to not mingle the internet enough and try to be remain update with the happenings. I think you can do a lot of things with a Twitter Bot wither for your own sole purpose or to solve a purpose for a community. _See_ [@100DaysOfCode](http://twitter.com/@_100DaysOfCode): it's a community bot.

Do check [Botwiki.org](https://botwiki.org/bots/twitterbots/), if you are interested in Twitter Bots, they have the vast collection of Twitter Bots in different programming languages.

See you on [Twitter](https://twitter.com/amanhimself)