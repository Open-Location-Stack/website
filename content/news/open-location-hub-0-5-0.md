---
title: "How we scale Open Location Hub 0.5.0 across multiple servers"
description: "Open Location Hub 0.5.0 uses Apache Kafka to divide the work by asset. What happens when we add a server halfway through a visit?"
date: 2026-12-14
draft: false
---

If a forklift spends five minutes in a loading bay, a UWB tag reporting ten times a second will give us about 3,000 positions. In FORMATION we'd like to show that as one five-minute visit. If we move half the work to a second server two minutes in, how does that server know when the forklift arrived?

Until recently, the Open Location Hub gateway queued work in memory. That made it awkward to share the load across servers, and restarting the gateway meant losing whatever was still in its queues.

For 0.5.0 we moved motion estimation and geofencing out of the gateway and started using Apache Kafka to divide the work across servers. If checking all those positions against geofences is what slows us down, we can now add machines just for that.

## Why Kafka?

LinkedIn built Kafka to handle the volume of activity on its website. Back in 2011, Kafka co-creator Neha Narkhede explained how you could use it to count visitors to a profile. If you use the member ID to decide where each page view goes, one machine can do all the counting for that member while other machines do the same for everyone else. [Narkhede's original example](https://www.linkedin.com/blog/engineering/open-source/project-kafka-distributed-publish-subscribe-messaging-system-reaches-v06)

We do much the same thing with the ID of the asset we're tracking, or *trackable* in omlox terminology. For cradle-to-grave tracking we expect an asset to outlive quite a few of its trackers. Even on a single trip we might switch from UWB indoors to GPS outdoors. Once we've linked both sources to the same asset, we want their updates to reach the same worker.

Kafka divides a stream into partitions and assigns each partition to one worker in a group. For the incoming stream we partition by source, preserving the order in which the updates arrived from each device. We then write a second stream, using the Hub and trackable IDs to pick the partition. That gives one worker all the readings it needs to estimate the forklift's position and velocity.

The geofence workers divide up those estimates the same way. Each worker checks its share of the forklifts against the loading bay boundary. Even if every forklift on site uses that one bay, we can spread the work across machines.

We designed the Hub to scale horizontally so a single system can handle occasional GPS updates from assets moving around the globe alongside much more frequent updates from UWB, Bluetooth and camera-based tracking systems across multiple sites.

How evenly we can spread that load depends in part on the feed. If a provider sends its entire fleet under one source ID, all those updates still have to pass through a single input partition before we can divide them up by vehicle. Optional collision detection runs separately, with one worker per tracking area.

## Halfway through the visit

Suppose the geofence workers are falling behind across several partitions. We start another worker on a second server and Kafka assigns it some of those partitions, including the one with our forklift.

The previous worker kept a record of which assets were inside each fence, when they arrived and which timers were still running. With each batch of results it saved that record and its place in the stream in a single Kafka transaction. By the time the new worker reads its first position, it has restored that state and knows the forklift has already been in the bay for two minutes.

Three minutes later, when the forklift leaves, the exit event includes the original arrival time. Even if FORMATION was offline for the entire visit, it can read the entry and exit events when it reconnects, provided they're still within Kafka's retention window. That's the other reason we chose Kafka. We can keep processing live positions while applications catch up at their own pace.

The [0.5.0 release notes](https://github.com/Open-Location-Stack/open-location-hub/releases/tag/0.5.0) cover the upgrade from 0.1.9. We've also documented [how the workers recover their state](https://github.com/Open-Location-Stack/open-location-hub/blob/37afab1/docs/architecture.md#kafka-processing-and-delivery) and [when adding workers helps](https://github.com/Open-Location-Stack/open-location-hub/blob/37afab1/deploy/kubernetes/README.md#plan-worker-capacity).
