# Releasing a reactiverse project to Maven Central

To simplify releases to Maven Central, Reactiverse projects can use Bintray.

The advantages are:

- you can upload several times the same version to Bintray in case of build issues
- Bintray can sync to Central with a one-button click

The [Reactiverse Bintray organization](https://bintray.com/reactiverse) is configured with credentials that allow to publish to the `io.reactiverse` group on Maven Central.

## Account setup

Create a Bintray account if you don't have one already.

Then ask the Reactiverse Bintray organization admin to add your account to the Reactiverse team.

## Repository setup

Ask the Reactiverse Bintray organization admin to create a repository for your project.

## Project setup

### Maven

First, make sure your project compiles with the [Maven Central requirements](https://central.sonatype.org/pages/requirements.html).

Then, browse to the project's Bintray repository page and click on _SET ME UP!_

In the popup click on _Uploading_ then _Deploying with Maven_ and follow the instructions.

Use `mvn deploy` (directly or via the Maven release plugin) to upload the release artifacts to Bintray.

## Sync to Maven Central

Browse to the project's Bintray repository page and open the _Maven Central_ tab.

Leave the _Close and release repository when done_ option checked and click on the _Sync_ button