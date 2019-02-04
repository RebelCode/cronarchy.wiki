# How it works

Cronarchy is a two-part system: a client and a daemon script.

The client consists of the code that runs within your WordPress plugin or theme. It exposes an API similar to WP Cron for managing your cron jobs. While the client _is_ able to directly run cron jobs, it is wiser to use a separate script for this task, one that is asynchronously pinged to allow it to work in the background without slowing down your site.

That's exactly what the daemon script is; a standalone PHP script which when pinged over a regular old HTTP(S) request, will load up the WordPress environment and run all pending cron jobs. If this sounds familiar, it's because this is how WP Cron works.