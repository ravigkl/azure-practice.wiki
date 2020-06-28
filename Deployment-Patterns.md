# Deployment Patterns

* Blue-green deployment
* Canary releases
* Feature toggles
* Dark launches
* A/B testing
* Progressive-exposure deployment

# Blue-green deployments
A blue-green deployment reduces risk and downtime by running two identical environments. These environments are called blue and green. At any time, only one of the environments is live. A blue-green deployment typically involves a router or load balancer that helps control the flow of traffic.

[Blue Green Deployment Diagram](https://github.com/ravigkl/azure-practice/blob/master/2-blue-green-deployment.png)

Let's say blue is live. As we prepare a new release, we do our final tests in the green environment. After the software is working in the green environment, we just switch the router so that all incoming requests go to the green environment.

Blue-green deployment also gives us a fast way to do a rollback. If anything goes wrong in the green environment, then we just switch the router back to the blue environment.

# Canary releases
A canary release is a way to identify potential problems early without exposing all users to the issue. The idea is that we expose a new feature to only a small subset of users before we make it available to everyone.
<img src="https://github.com/ravigkl/azure-practice/blob/master/2-canary-deployment.png"/>
[Canary Release Diagram](https://github.com/ravigkl/azure-practice/blob/master/2-canary-deployment.png)

In a canary release, we monitor what happens when we release the feature. If the release has problems, then we apply a fix. After the canary release is known to be stable, we move it to the actual production environment.

# Feature toggles
Feature toggles let us "flip a switch" at runtime. We can deploy new software without exposing any other new or changed functionality to our users.

In this deployment pattern, Mara and I build new features behind a toggle. When a release occurs, the feature is "off" so that it doesn't affect the production software. Depending on how we configure the toggle, we can flip the switch to "on" and expose it how we want.

[Feature Toggle Diagram](https://github.com/ravigkl/azure-practice/blob/master/2-feature-toggles.png)

For example, we could expose the feature first to a small number of users to see how they react. That random sample of users sees the feature. Or we could just let the feature go live to everyone.

But this deployment pattern might benefit Mara and me more than anyone else. The big advantage to the feature toggles pattern is that it helps us avoid too much branching. Merging branches can be painful.

# Dark launches
A dark launch is similar to a canary release or switching a feature toggle. Rather than expose a new feature to everyone, in a dark launch we release the feature to a small set of users.

[Dark Lunches Diagram](https://github.com/ravigkl/azure-practice/blob/master/2-dark-lunches.png)

Those users don't know they're testing the feature for us. We don't even highlight the new feature to them. That's why it's called a dark launch. The software is gradually or unobtrusively released to users so we can get feedback and can test performance.

# A/B testing
A/B testing compares two versions of a webpage or app to determine which one performs better. A/B testing is like an experiment.

[A/B Testing Deployment Diagram](https://github.com/ravigkl/azure-practice/blob/master/2-a-b-testing.png)

In A/B testing, we randomly show users two or more variations of a page. Then we use statistical analysis to decide which variation performs better for our goals.

# Progressive-exposure deployment
Progressive-exposure deployment is sometimes called ring-based deployment. It's another way to limit how changes affect users while making sure that those changes are valid in a production environment.

Rings are basically an extension of the canary stage. The canary release releases to a stage to measure effect. Adding another ring is essentially the same idea.

[Progressive Layer Deployment Diagram](https://github.com/ravigkl/azure-practice/blob/master/2-progressive-exposure-deployment.png)

In a ring-based deployment, we deploy changes to risk-tolerant customers first. Then we progressively roll out to a larger set of customers.

# Implementing the blue-green deployment

A blue-green deployment is something I can control. Switching a router is straightforward. It's easy and sounds safe. And in a blue-green deployment, management has an environment to evaluate. When they give the OK, we can easily switch. Let's start there.

So the question is, how do we implement a blue-green deployment in our pipeline?

# What are deployment slots?
Deployment slots are running apps that have their own host names.

I know we're not yet ready to deploy the website to production as part of the automated pipeline. But as a test, we can add a deployment slot to our staging environment.

Instead of setting up a load balancer or a router, we can just add a second slot to the App Service instance that we use in our existing Staging environment. We can call the primary slot blue and the secondary slot green.

[Swapping IP Address Deployment Diagram](https://github.com/ravigkl/azure-practice/blob/master/2-zero-downtime-deployment.png)

This way we can deploy new features without any downtime. We swap an application and its configuration between the two deployment slots. Basically we're swapping the IP addresses of the two slots.