Limelight is the system we use for computer vision. It is a box with VERY bright green LEDs, so be careful of your eyes. Each Limelight contains a [Raspberry Pi](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiKp8KjzdCDAxVIQzABHek0AJoQFnoECAcQAQ&url=https%3A%2F%2Fwww.raspberrypi.org%2F&usg=AOvVaw1CMY4GQDquv0ZSwfxNkhAy&opi=89978449)-like processor to do the vision processing for you, which is very helpful.

# PhotonVision
We use PhotonVision to (relatively) easily set up computer vision on the robot. In the code, we use PhotonLib to interface with the Limelight(s). For more info, see the [PhotonVision documentation](https://docs.photonvision.org/en/latest/index.html).

## Installation
Follow [PhotonVision's installation guide](https://docs.photonvision.org/en/latest/docs/installation/sw_install/limelight.html). It directs to the Gloworm installation because of similar hardware, but don't forget to upload the hardwareConfig.json file after setup! Also, for code, install [PhotonLib](https://docs.photonvision.org/en/latest/docs/programming/photonlib/adding-vendordep.html).

## Pipelines
PhotonVision and Limelight support multiple pipelines, which are systems for detecting specific types of objects/images. We mainly use AprilTags with 3D-tracking, but there are also ways of detecting colors, shapes, or reflective surfaces.

## Tuning
Before use, use the browser-based UI to set camera settings, pipeline, and the like. It can be accessed at <http://photonvision.local:5800/>. Make sure you calibrate the camera using [PhotonVision's calibration guide](https://docs.photonvision.org/en/latest/docs/calibration/calibration.html#calibrating-using-photonvision). 

## Coding
Use the [PhotonLib documentation](https://docs.photonvision.org/en/latest/docs/programming/photonlib/index.html) for reference. 
### Getting Basic Info
To create a camera:
```java
// Change this to match the name of your camera set in the UI
PhotonCamera camera = new PhotonCamera("photonvision");
```
Then, to get the result from the pipeline:
```java
var result = camera.getLatestResult();
```
If you need to see if there are any targets:
```java
bool hasTargets = result.hasTargets();
```
Then, to get the best-tracked target:
```java
PhotonTrackedTarget target = result.getBestTarget();
```
### Getting Field-Relative Pose
For tracking position, you need the layout of AprilTags in the field, which we retrieve from a file from WPILib like so:
```java
AprilTagFieldLayout aprilTagFieldLayout = AprilTagFieldLayout.loadFromResource(AprilTagFields.k2023ChargedUp.m_resourceFile);
```
Next, you need the robot to camera transform, which you define in Constants.java like this:
```java
Transform3d robotToCam = new Transform3d(new Translation3d(0.5, 0.0, 0.5), new Rotation3d(0,0,0));
```
Which describes a camera half a meter forward and left of the robot's center.

With these, you can create a PhotonPoseEstimator, which will estimate robot pose based on the AprilTags:
```java
PhotonPoseEstimator photonPoseEstimator = new PhotonPoseEstimator(aprilTagFieldLayout, PoseStrategy.MULTI_TAG_PNP_ON_COPROCESSOR, camera, robotToCam);
```
To get the robot position, then, use:
```java
EstimatedRobotPose estimatedPose = photonPoseEstimator.update(); // Returns pose with timestamp
Pose3D pose = estimatedPose.estimatedPose; // Get the Pose3d
```
We then combine the pose from the limelight(s) and the swerve odometry to get a final combined pose.