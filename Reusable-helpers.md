# Reusable helpers

For now, we will provide reusable helper functions to have an easy way for a postback to the servicenow instance. Since we are able to run async code in nodejs, the response to the request will not come right away, which is fine. This page will provide some reusable code snippets, which you can use in the meanwhile to post back results to the servicenow instance through a scripted rest api which is provided inside the Scoped App for ease of use.

Of course we will have to find some easier and more convenient way to do this, but for now, this should suffice for our purposes.