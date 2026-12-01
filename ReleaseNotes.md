<div style="text-align:right"><img src="https://raw.githubusercontent.com/gematik/gematik.github.io/master/Gematik_Logo_Flag_With_Background.png" width="250" height="47" alt="gematik GmbH Logo"/> <br/> </div> <br/>

# Release notes hospital-location-service
## Release 1.6.1
- Updated minor/patch versions of dependencies
- updated docker base image to gematik1/osadl-alpine-openjdk25-jre:1.1.4
- updated spring-parent to 4.1.19

## Release 1.6.0
- arranged jvm options
- fixed handling of falsy custom environment variables (false, 0) in helm chart
- added vex documents for vulnerability disclosure from the included dependencies
- updated docker base image to gematik1/osadl-alpine-openjdk25-jre:1.0.8
- updated spring-parent to 4.1.11
- updated inEK list

## Release 1.5.0
- spring boot 4 upgrade
- arranged jvm options and resource limits
- optimized custom environment variables handling in helm chart
- updated docker base image to gematik1/osadl-alpine-openjdk25-jre:1.0.5
- updated inEK list

## Release 1.4.0 
- updated base-image and updated from java 21 to java 25
- removed istio helm chart
- updated inEK list
- updated docker base image to gematik1/osadl-alpine-openjdk25-jre:1.0.4

## Release 1.3.3
- Updated dependencies
- removed feature flag FEATURE_FLAG_NEW_API_ENDPOINTS

## Release 1.3.2
- Updated InEK List (2025/11/07)
- Updated dependencies

## Release 1.3.1
- Updated InEK List (2025/09/19)
- Updated dependencies

## Release 1.3.0
- Updated InEK List
- Fix: InEK Update Jenkinsfile
- Updated dependencies
- add support for new API Endpoints

## Release 1.2.2
- Updated ospo-resources for adding additional notes and disclaimer
- setting new ressources in helm chart
- setting new timeouts and retries in helm chart
- updating dependencies

## Release 1.2.0 (2025-02-26)
- updated InEK List

## Release 1.1.11 (2025-02-24)
- updated Spring-Parent to 2.5.3
- updated base-image to osadl with included JRE 21

## Release 1.1.10 (2025-02-13)
- updated InEK List

## Release 1.1.9 (2025-01-10)
- updated InEK List from 10.01.2025
- updated Spring-Parent to 2.5.0
- uniforming parameters in Helm Chart

## Release 1.1.8 (2024-11-08)
- updated InEK List from 01.11.2024
- updated Spring-Parent to 2.3.11
- removed default values from Helm Chart

## Release 1.1.7 (2024-10-29)
- updated Docker Image to eclipse-temurin 21.0.5
- updated Spring-Parent to 2.3.9

## Release 1.1.6 (2024-08-23)
- updated Spring-Parent to 2.3.4

## Release 1.1.5 (2024-08-20)
- updated Spring-Parent to 2.2.4
- updated InEK List from 16.08.2024

## Release 1.1.4 (2024-07-03)
- updated Spring-Parent to 2.2.2
- updated InEK List from 28.06.2024

## Release 1.1.3 (2024-04-04)
- first official GitHub-Release