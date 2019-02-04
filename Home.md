# Introduction

Cronarchy is a pseudo-cron system similar to WP Cron. Unlike WP Cron however, Cronarchy exposes a more structured API and is developed for reliability, performance and consistent invocation.

We built Cronarchy in a way such that it can be distributed with plugins and themes without interfering with WP Cron and any plugins or themes that depend on it. This is in stark contrast with other solutions, such as [Cavalcade], which are intended to be used as drop-in replacements for the entire WP cron system. If you wish to give your entire WordPress site a cron upgrade, we recommend those solutions instead.

# Why use Cronarchy over WP Cron?

For us, WP Cron is an unreliable system that resulted in excess customer support. Often times what seemed like bugs in our plugins turned out to be a problem with WP Cron, be it a job not running, unexpectedly terminating or an errenous cron job holding back the rest of the job queue.

So we built Cronarchy. Here are some of the reasons why we think you should give a try:

* Object-oriented API
* DI-friendly
* Auto detects when it's stuck and resets
* Detects unexpected script failure, cancellation or abortion
* Better performance through the use of a dedicated jobs table
* Can be triggered programmatically

# How it works

Cronarchy is a two-part system: a client and a daemon script.

The client consists of the code that runs within your WordPress plugin or theme. It exposes an API similar to WP Cron for managing your cron jobs. While the client _is_ able to directly run cron jobs, it is wiser to use a separate script for this task, one that is asynchronously pinged to allow it to work in the background without slowing down your site.

That's exactly what the daemon script is; a standalone PHP script which when pinged over a regular old HTTP(S) request, will load up the WordPress environment and run all pending cron jobs. If this sounds familiar, it's because this is how WP Cron works.