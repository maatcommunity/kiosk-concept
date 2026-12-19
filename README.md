# MAAT · The kiosk challenge

It's 6:55 pm at a Brazilian Jiu-Jitsu academy. Two classes start in five minutes. A queue is forming at the tablet by the entrance, and the coach is already on the mat.

**Build the experience of checking yourself into class.**

## The setting

Everyone shares one tablet. Some members booked ahead. Others just turned up. There's no receptionist to help.

A member should be able to find a class, identify themselves and check in. They should know what happened, and the next person should be able to use the kiosk straight away.

You decide how that works, what belongs on screen and how it should feel. Make reasonable assumptions where the gym's policies are unclear.

## What to build

Spend **4–6 hours** on a working tablet app using your preferred mobile stack. Pick one device size and orientation. Local data and in-memory state are enough. We'd rather see one experience you’ve refined than a long list of features.

Use the fictional [classes](data/classes.json), [members](data/members.json) and [bookings](data/bookings.json) as your starting point. Treat the schedule as today at 18:55 local time, whenever we run the app. Each booking links a member to a class. A non-null `checkedInAt` means they've arrived. Feel free to reshape the data.

## Visual direction

The [Figma board](https://www.figma.com/design/rplg7LQVFtiz2BLgbpcqiM/MAAT?node-id=2-2) shows how the brand feels in other settings. Use it as inspiration for your own direction. The same [board](assets/brand/direction.png), [wordmark](assets/brand/wordmark.svg) and [monogram](assets/brand/monogram.svg) are available here. MAAT uses Univers LT Std for text and Yamantaka Thin for large headlines. Pick freely available alternatives that fit your direction. You don’t need to buy any fonts.

![MAAT wordmark and monogram on orange, training photography, typography, an event poster and a member pass](assets/brand/direction.png)

## Working with AI

We use AI in our daily work and encourage you to use it too. Choose your tools. Be ready to explain the code, how you checked it and what you changed along the way.

## What to send

Share a repository we can access, with setup steps and the device you tested on. Add a few sentences about a decision you're proud of, something you left out and what you'd reconsider with more time. If you used AI, include one specific suggestion you changed or rejected and why. No chat logs needed.

We look for product judgment, visual and interaction craft, readable code and evidence that you understand your work. In the interview we'll try the app together, discuss your decisions and make a small change. You can use your usual tools.
