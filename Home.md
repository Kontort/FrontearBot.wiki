This page hopes to simplify how to setup the RedditBot project

## Creating a Reddit app

Although it's not necessary, it's heavily recommended that you create a new Reddit account for your bot. This is not only more secure, but protects your account in the event that your bot gets banned from either specific subreddits or Reddit itself

Once that's done, navigate to [reddit.com/prefs/apps](https://www.reddit.com/prefs/apps/), and create a very simple application for your bot

- Set the name to whatever the name of your bot will be
- Select your application to be a *script*
- You can also give a small description. This however, is optional
- At the time of writing, a *redirect uri* is mandatory for some reason. You may input `http://127.0.0.1` as a dummy value

You'll notice that your application will have been successfully created, and you'll see some new information

![](https://puu.sh/EN44t/68279b6aac.png)

The values you want are

- The wacky string below *personal use script*
- The similarly wacky string as the value of *secret*.

These values correspond to `client_id`, and `client_secret`. These will be used later for your bot, so keep these handy.

## Installing PRAW

You now need to install PRAW. Please read the [PRAW](https://praw.readthedocs.io/en/latest/index.html) docs for information about such, including troubleshooting. The command itself is `pip install praw`

## Setting up the environment

Finally, the big moment has arrived. It's now time to setup your configuration file, and finally get your bot connected to Reddit, but first, you need to create a **./praw.ini** file, which will contain the information for your bot. As a reminder, do **NOT** ever share this file, no matter what. This is sensitive information, and you should **NEVER** share it publically.

```ini
[RedditBot]
client_id=...
client_secret=...
username=...
password=...
user_agent=...
```

### Client_ID

This is simply the value you copied from the first section. It was the value directly below *personal use script*.

### Client_Secret

This is also a value copied from the first section. It was located as a property of *secret*.

### Username

This is the username of the Reddit account where you created the app.

### Password

This would obviously be the password of said Reddit account

### User_Agent

This is an interesting little value. For now, just treat it also like a username. Reddit will usually ban this value if your bot engages in any kind of rule breaking, meaning your application will stop functioning. To prevent this, you need to usually change the user agent. Keep in mind, I am **NOT** endorsing the fact that you should be trying to circumvent bans like this, as it'll lead to your whole account banned. Instead, just keep in mind that this value remains unique, so that it can't accidentally be banned by someone else.

For example, if 2 people create a bot with the same user agent, and one of them gets the bot banned, the other's bot will also stop working. To avoid such situations, we need a relatively creative user agent. This can really be anything, so get creative.

### Running your very first bot

It's nearly complete. We can now log the bot into the Reddit network through PRAW. Let's first `import praw` at the very top of your python script. We can then use `praw.Reddit(...)` to log our bot in, and then finally use `user.me()` to check if it's logged in or not.

```python
import praw

reddit = praw.Reddit("RedditBot") # this value is meant to match the tag you chose for your praw.ini file
print("Logged in as %s" % reddit.user.me()) # should print your username
```

Congratulations, you have now setup your bot. You can now begin to program fancy functionality for your bot.