# Jamf MDM Lab: Secure iPad Workstation

## Overview

This lab documents an iPad enrolled in Jamf Now, with a Blueprint used to apply security settings and test remote management. This is a configuration lab with documentation and screenshots, so no application source code is required.

**Tools:** Jamf Now, Apple Push Certificates Portal, and iPadOS Safari.

**Device:** iPad Pro, 12.9-inch, 5th generation.

## 1. Connect Jamf Now to Apple

1. Downloaded a certificate signing request from Jamf Now.
2. Used the Apple Push Certificates Portal to create the APNs certificate.
3. Downloaded the certificate and uploaded it to Jamf Now.

The lab recorded an active APNs connection at the time of setup. Certificate validity must be checked separately for current use.

![APNs configuration](apns.png)

## 2. Configure a Blueprint

1. Created a Blueprint named personal ipad lab.
2. Required a passcode with at least six digits.
3. Disabled the camera as a visible policy test.
4. Assigned the Blueprint to the enrolled device.

![Blueprint dashboard](blueprints.png)

## 3. Configure Open Enrollment

1. Enabled Open Enrollment.
2. Set an access code.
3. Selected the lab Blueprint as the default.
4. Used the enrollment URL on the iPad.

![Open Enrollment configuration](open-enrollment.png)

## 4. Enroll the iPad

1. Opened the enrollment page in Safari.
2. Entered the enrollment access code.
3. Downloaded and installed the management profile through Settings.
4. Confirmed the iPad appeared in Jamf Now under the intended Blueprint.

![Device inventory](devices.png)

## 5. Validate management

The original lab notes record that the camera restriction applied and that a remote Lock Device command locked the iPad. These are recorded lab results, not a new test of the current device state.

## Skills demonstrated

- APNs certificate configuration
- MDM enrollment and inventory
- Blueprint policy assignment
- Passcode and restriction settings
- Remote management verification
