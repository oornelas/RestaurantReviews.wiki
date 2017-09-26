# The Approach

The approach to a solution to this exercise was the following:

## The Ratings

There are plenty of apps out there to rate restaurants, Yelp being the gold standard. However, there are not as many apps focusing on rating the actual dishes. So the idea here is that users will rate dishes which in turn will create a rating (or Awesomeness Level) for the restaurant that dish is from.

## The Tech Stack

I wanted to be out a bit of my comfort zone, yet not so out that it would take me ages to complete even simple tasks. So I settled with the following tech stack.

* **.Net Core 2.0** : Highly portable and the youngest of the .Net family definitely a long awaited addition.
* **Cosmos DB** : Planet scale NOSQL database offering from Microsoft, super fast and really easy to use.
* **Asp.Net Core 2.0 WebAPI** : All the great things from its big brother and more.
* **Azure Web Apps Continuous Deployment** : Being able to set this up in Azure to automatically pull from GitHub to build and deploy is just great.
* **Swagger UI** : Just an awesome way to quickly both document and test REST endpoints.

## The Road Ahead

This is a very minimal implementation right now but with all the pieces in place to be built into a full fledged API.
The following things are currently missing or need strengthened:

* **Input Validation** : Just some very light validation available right now on the models, needs to be strengthened.
* **Unit Tests** : I tried to start this with a TDD approach but some of the initial discovery and getting things wired up in a new dev environment ate some time but the architecture should allow for tests to be written easily and have very high code coverage.
* **Authentication** : The idea is for the API to use tokens for authentication and figuring out who you are specially when calling the API to add/delete or modify entities. However even though the basic data structures are in place, I still need to build out the authentication calls to generate tokens (JWT) and use then to authenticate some of the endpoints.
* **General Cleanup** : There are some things that could get tighten up, specially around the controllers, some patterns there that could be extracted into reusable methods.
* **Review Average Propagation** : Didn't have enough time yet to average the individual dish reviews and propagate them to the dish and then the restaurant. Hopefully coming soon.
* **Photos?** : You can't have a good review app with some photos of the restaurant and dishes, this would be a great addition. 
