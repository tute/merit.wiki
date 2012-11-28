_This is an explanation of how does merit process reputation starting from an HTTP request made to an endpoint with associated rules[1]. It's meant for merit developers, not directly helpful for application set up._

1. Merit sets an application-wide `after_filter`, which creates a `merit_action` for the request if that controller/action pair has associated rules.

2. Controller `after_filter` tells `MeritAction` class to process it's unprocessed activity (this will typically be the newly created `merit_action`). It can be done synchronously (default) or as a background job.

2. `merit_action` asks to it's related `rules` (there may be more than one that apply) to grant badges and points if apply.

3. Each `rule` grants (or removes) badges or points from it's related meritable resource according to conditions defined by the application[1].

[1] Reputation rules are set in the application via the DSL defined in files `rules_{badge|points|rank}_methods.rb`