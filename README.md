# Built by Darsh

I like following the data behind what people see on screen. In ZappChat, that’s a message reaching the other person. In Parcel Pantry, it’s an order from a raw file becoming part of the daily sales total.

## On my workbench

### Parcel Pantry

Order files tell you what people bought. Menu files add details about each item, and location files show where the orders went. I’m bringing those files together in Databricks so a restaurant can track daily sales, see which dishes sell most, and compare cancellation rates across delivery areas.

I use Spark SQL and Delta Lake to clean the records and prepare them for reporting. An order with three dishes still counts as one order. I use the individual items to see what sells, but count the order total only once when calculating revenue.

## Other things I’ve built

### [imaginAI](https://github.com/darsh-builds/imaginAI)

A text-to-image app where users can write a prompt, generate an image, and download it. I built a credit system for image generation and integrated Razorpay so users can top up their balance.

### [ZappChat](https://github.com/darsh-builds/ZappChat)

A one-to-one chat app that supports text and images. I used Socket.IO so new messages and changes in online status show up without refreshing the page.

[Find me on LinkedIn](https://www.linkedin.com/in/darshparikh00/)
