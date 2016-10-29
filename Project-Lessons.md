Misfit of P2P model
-------------------

For a long time, we were thinking about leveraging P2P model to outsource the deployment of execution nodes. There are two primary concerns with this model.

1. Security requirements are much more complex.
2. Cognitively, this deployment model is equivalent to a teacher asking the students to self-evaluate. It may be difficult for teacher / evaluator to accept such a model.

Instead, if we put emphasis on making the execution node infrastructure auto-scalable in a trusted environment, we get more tangible benefits.


Security Model
--------------
Each component of project currently uses asymmetric PKI using SSL certificates. This setup only provides secrecy, but not the authentication. We need to use symmetric key setup from NaCl (sodium) security library to provide symmetric security.


