1. check copyright dates in doc sections in MQTTAsync.h and MQTTClient.h

2. update version number (major.minor.patch) in version files
    * also in main CMake file to match

3. update version numbers in doc sections in MQTTAsync.h and MQTTClient.h 

4. update version numbers in artifact_linux.yml and artifact_macos.yml workflow files

5. check binary backward compatibility

6. merge develop branch into master
     - make sure version in version files is correct in master as well as develop

7. Ensure version numbers in artifact_linux.yml and artifact_macos.yml workflow files in the master branch are correct

8. generate docs (make html) and update the docs folder
     * don't forget the .nojekyll file in the docs directory to allow pages starting with _ in Github docs

9. push all updates and make sure the builds work

10. tag the release, assuming all the previous steps have worked 
     - ensure the tags are correct before pushing!

11. update the release with the build artifacts

12. update the Paho website - and any other online docs