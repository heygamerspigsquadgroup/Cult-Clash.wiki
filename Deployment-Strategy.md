# Goal of deployment

1) Backend code should be in a scalable container behind a loadbalancer
2) Backend needs a mongodb running to keep rooms in sync
3) Frontend is just UI, so we can put this in s3 for usage
4) We'll want our main url, but maybe lets make a way for PRs to be put up there so we can playtest automatically (may cost me some money but w/e I'm fine)
5) Automated is best. PRs->environment, master->beta, push button->prod. Can run tests on any of these. Manual should be fine for now, but could run automated tests as well if we really want. Maybe just run semistandard to make sure our js code is similar to each other?

# Technology
- CloudFormation
- Terraform
- Semaphore

