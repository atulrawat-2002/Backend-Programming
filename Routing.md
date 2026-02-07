# Routing
Routing defines which end point your api want to hit


A backend route is identified by both:
HTTP METHOD + URL

So these are different routes, even though the URL is the same:
GET    /users
POST   /users
PUT    /users
DELETE /users


- Type of Routing

1. Static Routing
The url does not contains any variable such as Id or name.

2. Dynamic Routing
It’s called dynamic ’cause the route is flexible a part of the URL can change based on the request.

- Query Params
/api/profile/me?query=same+value
Sometimes, we want to send extra data with a GET request, but we can’t send a body with GET like we do in POST.
That’s where query parameters come in.

They allow us to pass small pieces of data directly in the URL.

app.get('/api/search', (c) => {
  const query = c.req.query('query');
  return c.json({
    message: `You searched for: ${query}`
  });
});

- Nested Rotes
Nested route means one route is “inside” another it’s like a path that goes deeper.

For example:
/api/profile/me/12/posts/101

This route has layers:

/api/profile/me – the base route
12 – the user ID
/posts/101 – post number 101 of that user


- Route Versioning

Sometimes APIs modified or grow over time. To avoid breaking old apps, we use versioning.

It’s like saying: “Hey! This is version 1 of the API.”

So instead of:
/api/profile/me
we use:
/api/v1/profile/me


- Catch-All Routes

Sometimes, users (or you) might hit a route that doesn’t exist. To handle that, we use a catch-all route.

This route catches any request that doesn’t match the routes you defined.

app.all('*', (c) => {
  return c.json({
    error: 'Route not found',
    availableEndpoints: [
      '/api/profile/me',
      '/api/profile/:id',
      '/api/search?hero=name',
      '/api/profile/:id/powers/:powerId',
      '/api/v1/profile/me',
      '/api/v2/profile/me'
    ]
  }, 404);
});