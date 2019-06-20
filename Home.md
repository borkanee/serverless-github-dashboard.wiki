# Architecture
[[https://github.com/borkanee/serverless-github-dashboard/blob/master/img/report/report_all.png]]

# Oauth Flow
[[https://github.com/borkanee/serverless-github-dashboard/blob/master/img/report/oauth.png]]

**Server:** <br>
Right at the beginning I decided to go along with a serverless approach. This was not because I understood the pros and cons with that architecture but because I wanted to learn something new and to figure out by self if it was something worth pursuing. Reading articles and blogs can be of some help but when it comes to serverless, most of them bring up the pros, give some examples of how you can use it and leave out the hard part. As with everything else, frameworks are there to help with common tasks and when doing serverless on AWS, the 'Serverless Framework' for Node seems to be a very popular one. To be honest, I didn't even consider anything else since the framework was originally released for building applications exclusively on AWS Lambda. With over 6 million deployments handled, it seemed like the right choice. Getting up and running was relatively easy, but working with configuration in a yml-files is a challenge for sure! So far, this is something that has got me into hours and hours of small problems, endless searching on the web and lots of "pulling my hair out". The documentation is good but most of the examples are simple Hello-World type of examples, which doesn't add much when more complex issues are introduced. The whole point of the 'Serverless Framework' for Node is to simplify the process: Building, debugging, and deploying functions to the cloud. But this introduces a problem. What is actually happening behind the scenes? Searching the crazy amount of documentation on AWS and trying to understand all the different services they offer is simply beyond the scope of this assignment. Therefore all the components that are actually talking to each other behind the scenes might not be part of the image above. That is actually the whole point with serverless, let someone else handle that part for you and concentrate on the functionality. Therefore the name: Serverless.

What I do know is this: <br>
My backend functions are deployed to AWS. <br>
I get a specific URI for route handlers I specify. <br>
I can use those URI:s when calling the backend-functions from the client application, or from other places such as redirecting from GitHub in the OAuth flow.

**Client:** <br>
I have not worked with client-side frameworks such as Vue, React or Angular before and for this application it made sense to me to try out React. There are tons of crash courses online and it's fast to get up and running with 'create-react-app'. Just as with the serverless approach, understanding React has been a trial and error process but overall it has been okay so far. I cannot confidently say that I'm following best practices in all of my React components, there is plenty of ways to solve one problem, but this is something that will improve over time I believe. 


One important thing here is the way the client talks to the GitHub API. I basically have two choices:


1. The client is smart, let the client do direct calls to GitHub API, leave out the serverless functions as they are only used for saving data and processing webhook payloads. This requires the client to have access to client IDs and other information that probably should be kept secret. It also requires the GitHub access token to be stored client side <br>
2. Do all the talking with GitHub API through serverless functions. Client IDs, secrets and other vulnerable information is stored in environment variables. This is how I'm tackling the problem at the moment but it doesn't mean I will not change the implementation. 

Picking the correct framework or picking one at all is a hard decision and should mostly be based on what the project calls for I think. But in some cases just like this one, it's hard to motivate one or the other due to lack of experience. Sometimes, when time is an issue, it simply comes down to what we are most comfortable with. For this assignment, I chose new technologies and frameworks. In a real world scenario with a customer and a tight deadline, I would probably go with what I am or the team is most comfortable with. 

**OAuth Flow:** <br>
I decided to include the OAuth flow as well. At first glance, you might get the impression that there's a lot of redirecting, just simple functions passing along data. There is a reason for this, as I mentioned before: I don't want my client IDs, secrets, states etc to be visible on the client application. I have seen examples of this in SPA-applications doing a serverless approach and to me it just kills the whole point with having secrets. 

**WebSocket:** <br>
In december, 2018, AWS announced API Gateway WebSockets support and it took a couple of months for the Serverless community to implement it in the framework as well. As of February 20th, the framework now includes built-in support for WebSockets. I was a bit worried at the beginning how I would solve this problem, since I want realtime notifications when something happens on GitHub. I thought about setting up a simple socket server in Node with Express or something similar but now I have a simple Lambda socketHandler that receives payloads from GitHub and sends messages to the client. When the client connects, a dedicated connectionId is used to send messages back to that specific client. I have plenty of reading to do here but I'm confident I will get it to work.

- - - - - - - - - - - - - - - - - - - - - -

**UPDATES:** <br>
Instead of sending notifications to Slack when the user is not using the application, I'm using a Service Worker and Web Push. It was quite easy to implement and fun to try out since I've never used it before. When the user enters the application next time, the latest notifications will be presented. <br>

I have not yet implemented a good way of securing the API or storing tokens instead of asking for new. This is simply due to lack of time. At the moment, after GitHub redirects back to my authCallback function with an access token I just simply set it as a cookie (http only and secure) and redirect to the client. This is only a temporary fix. <br>

The application is far from complete. Much time have been spent on figuring out React and Serverless, fixing config files and trying to understand different AWS-services. 


