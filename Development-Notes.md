# Development Notes

This page contains notes as a developer I'm collecting as I go.

## Github API Rate Limit
If you are developing something that requires a lot of starting and stopping of the server, you will hit the Github public API rate limit.
To figure out when the rate limit window will reset (so you can continue):

1. Get the UTC Epoch seconds of when it will reset
```
curl -i 'https://api.github.com/repo/<username>/rate_limit'
```
Copy the number next to the header: X-RateLimit-Reset:

2. Convert this into a human readable date time at [epochconverter.com](http://www.epochconverter.com/)

3. Take a break until then. It's usually an hour after you hit the limit.

## Config Notes
### Cloudinary
Cloudinary is the most capable and best performing cloud image service on Heroku. Others are not even close, as I found out in real life via issue #45.  
To make use of Cloudinary, you have to place the images there yourself (I've not included a task for this making use of Cloudinary npm). However, that's pretty easy for small numbers of images.  
On the cloud host (Heroku in this example), make sure to set IMAGE_SERVICE_URL to 'http://res.cloudinary.com' and CLOUD_NAME to the name of your cloud on Cloudinary.
The background images named in the routes in FRED will be pulled off your cloud and sized automatically as required.  
I would have made use of the Cloudinary npm package for service requests, but it is huge. For example, you can't just include the util url part of the package, and you must load the entire lib which includes lodash (so it has to all be there in your client-side bundle - Even all of lodash!).

## Code Analysis
### Codacy
Trying out the Codacy service.

[![Codacy Badge](https://www.codacy.com/project/badge/60366103040442ad9fbf5f8e33373f18)](https://www.codacy.com/public/alex/flux-react-example)

To get an additional opinion on the static analysis, I ran `Plato` against the project. I'm new to `Codacy`, so this was an step that connected my past tools with the new, and helps me evaluate Codacy.

### Plato
I'm opting for using global plato, `npm install -g plato`, to keep development tools running on git hooks, cloud based, and out of the project source as much as possible. Referring to plato analysis is just putting a past perspective forward on the state of the source for me. Here is the main command I used to generate the report \(run from the project root directory\):

```shell
plato -r -d reports/plato -l .jshintrc -t "Flux-React-Example" -x 'node_modules\/*|dist\/*|assets\/*|reports\/*|tmp\/*|Gruntfile.js' ./**
```

## Contact Service
When the flux-react-example creates a contact, it calls the Contact Service. On the server, the Contact Service inserts a new contact into an AMQP compliant queue, which is picked up by a queue consumer worker process. When a new contact is inserted into the queue, the queue consumer worker is notified and it sends the mail using a well-known mail service.

The flux-react-example Contact Service relies on node packages:
  1. [amqplib](https://github.com/squaremo/amqp.node/)
  2. [nodemailer](https://github.com/andris9/Nodemailer)

These are configured for flux-react-example in configs/contact.

### Results
In development mode, flux-react-example defaults to post outgoing mail to a local AMQP broker.
If one does not exist, in the browser you should get a 400 response from the POST that creates a new contact.
If one does exist, the new contact is added to the queue. You can run the contact worker process to send the queued mail message to a well-known mail service.

### Queue
Here is what I did to setup the AMQP queue on my development machine:
  1. [Debian Install](https://www.rabbitmq.com/install-debian.html)
  2. [Enable Management](https://www.rabbitmq.com/management.html)
