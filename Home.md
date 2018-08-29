Welcome to the slashClock wiki!

# Organization setup

To deploy the project to a new org, some configuration is required.

1. Enable Communities
2. Create a **Public** community using the "Build Your Own" template at the root path
3. Create a **My slashClock** community using the "Customer Account Portal" at the "my" path

After enabling Communities, setup of Force.com Sites is required.

1. Enable Force.com Sites
2. Create an **API** site using the "Build Your Own" template at the "api" path
3. For the API site, grant Apex class access to the `ClockResource` class

Finally, create a few reports as sanity checks.

* All Time Entries This Week
* All Slash Command Errors This Week

# About the project

Made with ❤️