Mirror is a solution of microservices management and use. The idea originally comes from my first design architect back to 2013 where we're facing a challenging of unpredictable future product requirements, unstable team and a combination of migrating old applications with developing new applications. It was a greenfield project and we were looking for a solution which let us continues integrating new features with all those frequent changes. Also, we hope the life cycle of deploying new features would be possible when we need to keep getting our users feedbacks to adjust our direction.

When there I suggested a solution of API base, service-oriented, reverse proxy and cross-platform application and later developed and successfully deployed it. Its original goal was also to apply the practice of DDD with loosely coupled applications.

Unlucky, the project terminated with the department due to an external reason. For years I desire to make a public and more enhanced version ever since but still couldn't find an entry point to 'descript' what it is.

The final idea came out when I was on a train from Dublin to Limerick and recalling a scene of One Peace where Charlotte Brûlée could transfer to anywhere through mirrors.

That's what I want!

The original design of the project is to give a participant (service provider or consumer) a gate which can reach to another one (service) without concerning about the detail of where the result comes from. All you need is just to ask (send a request) to Mirror.

To achieve this, Mirror offers a public/subscribe API management platform with all the configuration about the transaction: address, protocol, cache, log, etc. On the client side, a client component is provided for it to send a request to Mirror with the service ID and request content for the response.
