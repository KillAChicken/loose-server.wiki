Welcome to the loose-server wiki!
=================================
Loose server is a simple configurable server, suitable for standalone stub servers and mocks for unittests.

How it works
------------
Loose server is a ``Flask`` application. Incoming requests are checked against created rules. The first match will provide a response.
The flow is the following:
1. Rules are created in the server.
2. Responses are set for the rules.
3. When the server receives an incoming request, rules are checked one by one to find a matching one.
4. The response of the rule is returned by the server.