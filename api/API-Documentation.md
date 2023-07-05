# Overview
OpenFish provides an API to access stored marine footage, and video annotations / labels, allowing clients to retrieve and filter the data.
Clients can download segments of footage or video annotations by querying by location, time, and other parameters.

OpenFish's API has three types of resources it deals with: capture sources, video streams and annotations. Capture sources are cameras that produces video streams, and each has a name, location, camera hardware information and an optional unique identifier - site ID. Video streams are captured videos and have a start time, end time, stream URL and linked capture source. Annotations are used for labeling interesting things in videos. They store a linked video stream, a bounding box, a start and end time, the observer's name, and the observations themselves. Observations have a flexible format, they use key-value pairs so you can add all sorts of different information. Most commonly used is `species=<species name>`.

# API Documentation
- [General Usage Notes][general-usage-notes]
- [Capture Sources][capture-sources]
- [Video Streams][video-streams]
- [Annotations][annotations]

[general-usage-notes]: https://github.com/ausocean/openfish/wiki/general-usage-notes
[capture-sources]: https://github.com/ausocean/openfish/wiki/capture-sources
[video-streams]: https://github.com/ausocean/openfish/wiki/video-streams
[annotations]: https://github.com/ausocean/openfish/wiki/annotations

