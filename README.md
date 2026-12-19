# MAAT · The kiosk challenge

It's 6:55 pm at a Brazilian Jiu-Jitsu academy. Two classes start in five minutes. A queue is forming at the tablet by the entrance, and the coach is already on the mat.

**Build the experience of checking yourself into class.**

## The setting

Everyone shares one tablet. Some members booked ahead. Others just turned up. Some don't even have their phones with them. There's no receptionist to help.

A member should be able to find a class, identify themselves and check in. They should know what happened, and the next person should be able to use the kiosk straight away.

You decide how that works, what belongs on screen and how it should feel. Make reasonable assumptions about the different people and situations you might encounter.

## What to build

Plan for **6–8 hours** and stop after eight, even if you haven’t finished. Build a working tablet app using your preferred mobile stack. Local data and in-memory state are enough. We'd rather see one experience you’ve refined than a long list of features.

Use the fictional [classes](data/classes.json), [members](data/members.json) and [bookings](data/bookings.json) as your starting point. Treat the schedule as today at 18:55 local time, whenever we run the app. Each booking links a member to a class. A non-null `checkedInAt` means they've arrived. Feel free to reshape the data.

## Visual direction

The [Figma board](https://www.figma.com/design/rplg7LQVFtiz2BLgbpcqiM/MAAT?node-id=2-2) shows how the brand feels in other settings. Use it as inspiration for your own direction. The same [board](assets/brand/direction.png), [wordmark](assets/brand/wordmark.svg) and [monogram](assets/brand/monogram.svg) are available here.

MAAT uses Univers LT Std for text and Yamantaka Thin for large headlines. Feel free to explore other references and use alternative typefaces that fit your direction. You don’t need to buy any fonts. We care about the coherence of your design and the decisions behind it.

![MAAT wordmark and monogram on orange, training photography, typography, an event poster and a member pass](assets/brand/direction.png)

## Working with AI

We use AI extensively in our daily work and encourage you to do the same. Choose whatever tools help you do your best work.

Be prepared to explain your architectural decisions, the reasoning behind your implementation, how you verified that it works and what you changed along the way.

**You own everything you submit.**

## What to send

Share a repository we can access, with setup steps and the device you tested on.

Include a short personal reflection covering a decision you're proud of, a trade-off you consciously made and something you'd reconsider with more time.

**Please write this reflection yourself, without AI assistance.** We're interested in hearing your own thoughts and reasoning. A few sentences are enough.

We look for product judgment, visual and interaction craft, sound architectural decisions and evidence that you understand your work. In the interview we'll try the app together, discuss your decisions and make a small change. You can use your usual tools.

Good luck!
