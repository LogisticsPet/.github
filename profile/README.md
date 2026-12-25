# LogisticsPet 🚚

Welcome, and thanks for stopping by!

LogisticsPet is a pet project about building modern cloud infrastructure for logistics applications. The idea is
simple: describe everything in Git, let automation do the work, and be able to bring a whole platform up or take it
down whenever needed.

## What it is about

- **Everything as code:** Kubernetes on AWS, managed with GitOps using Flux and Crossplane
- **One platform to manage the others:** a central `core` platform that creates new ones on request
- **Self-service:** a developer portal built with Backstage
- **Cost aware:** things run only when they are needed

## Where we are

The core platform can be created and removed automatically, and the first version of the developer portal is in
place. Creating further platforms is designed but not yet tried for real.

## Roadmap

- ✅ Core platform on AWS
- ✅ Move from Terraform to Crossplane
- ✅ Developer portal, first version
- 🔜 GitHub organisation managed from Git
- ⏳ Portal templates and a live view
- ⏳ Child platforms
- ⏳ Better logs and metrics

## Explore

- 📖 [Documentation](https://docs.logisticsonline.nl/)
- 🌱 [cloud-bootstrap](https://github.com/LogisticsPet/cloud-bootstrap): how it all starts
- ⚙️ [platform-gitops](https://github.com/LogisticsPet/platform-gitops): what runs on the platform
- 🧩 [platform-apis](https://github.com/LogisticsPet/platform-apis): how new platforms are described
- 🚪 [platform-portal](https://github.com/LogisticsPet/platform-portal): the developer portal
