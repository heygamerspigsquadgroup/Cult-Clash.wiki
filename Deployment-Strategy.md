# Goal of deployment

1) Backend code should be in a scalable container behind a loadbalancer
2) Backend needs a mongodb running to keep rooms in sync
3) Frontend is just UI, so we can put this in s3 for usage
4) We'll want our main url, but maybe lets make a way for PRs to be put up there so we can playtest automatically (may cost me some money but w/e I'm fine)
5) Automated is best. PRs->environment, master->beta, push button->prod. Can run tests on any of these. Manual should be fine for now, but could run automated tests as well if we really want. Maybe just run semistandard to make sure our js code is similar to each other?

# Technology
- CloudFormation
- Semaphore
- Docker (with autoscaling!)

# Resources
- <https://github.com/pgarbe/containers_on_aws>
- <https://github.com/sjevs/cloudformation-s3-static-website-with-cloudfront-and-route-53>
- <https://github.com/marketplace/semaphore>

# Basic Flow
1) build application
2) package docker for backend
3) Run cloudformation for vpc, route53, mongo
4) Run cloudformation for containers & s3
5) invalidate cloudfront for s3 content

# Will need
1) route53 master domain for all of our code
    * should have .cult-clash.com or similar. Must be configured beforehand
    * will use api prefix for backend
    * will use no prefix for master, beta for beta, and then pr# for pull requests
2) need to create a dockerfile for our backend code
3) create a sh script to run all of the basic flow steps with variables passed in via semaphore
4) need a semaphore account (free for our repo!)
