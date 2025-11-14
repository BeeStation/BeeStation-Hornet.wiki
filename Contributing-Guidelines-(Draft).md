Below are a set of rules for contributing to the codebase, these are intended to help us manage the content being produced and to help you avoid unexpected surprises such as a pull-request being closed after it has been completed.

⚠️ **Rules marked with an exclamation mark are important, and may be grounds for a ban if done negligently or maliciously.**

# Pull-Request Rules



## Atomisation

- Aim to keep pull-requests as small as possible, each pull-request should aim to achieve a core goal and should only have the changes necessary to achieve that goal.
- All pull-requests should be prepared to justify why any included changes cannot be split from the pull-request.
- Large pull-requests (Likely to exceed 50 files) require approval. To acquire approval, create a post inside the thinktank forum channel on discord and explain your plans for the pull-request. This allows us to request atomisation of the content prior to any work being done.

## Design/Balance

- Pull-requests 

## Ports

- ⚠️ You must link to all pull-requests that you have taken code from, including partial ports or ports used to see how another codebase achieved something.
- ⚠️ You must not port content from a codebase with a different license without permission from both a Beestation maintainer, and every single contributor who worked on the content for that codebase. **This includes Goonstation**.
- If a port requires a dependency unrelated to the core content of the port, the dependency must be ported as a seperate pull-request unless the scope of the dependency is very small (such as a function that isn't used elsewhere).
- All ports must respect Beestation content and changes, and be fully prepared for the potentially significant work that may be required to adapt unique Beestation changes to work with the ported content.
- Ported content may be subject to significant feature requests so that the content fits with the vision for existing Beestation content. Prior to porting new content, you should discuss the ported content in the thinktank channel on discord by creating a forum post explaining your plans.

## Licensing Rules

- ⚠️ Any time you include a sound file, you must indicate where you sourced that file from and update sound/attributions.txt.
- ⚠️ Any time you use content from somewhere else, if you cannot find a license then you are not allowed to use it.

## Bounties

- Pull-requests completed for a private bounty should **not** disclose this information on the pull-request, so that the PR is treated like normal.
- Pull-requests for bounties do not get special exemptions to design rules and still need to be properly discussed prior to development, or may be closed upon completion.
- Bounties should not be advertised on the Github, we do not facilitate bounties and all bounties are done privately outside of Beestation.