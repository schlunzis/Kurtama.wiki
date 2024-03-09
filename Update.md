This page will contain information that might be usefull when updating certain parts or modules of the project.

# Update Dependencies

The process of updating depedencies will mostly be done with dependabot. Normally, all new updates will be detected automatically and a pull request will be created by the bot. The process of accepting these PRs is defined in the way, that one developer must check and approve the update. A second developer is needed to finally accept the PR and merge it into the development branch. 
Yet to be implemented unit tests will be used to make looking for breaking changes easier.

# Update Java Version

Updating the Java Version requires the developer to set the version in different places in the project. The most important part will be the root `pom.xml`-File of the project. Additionally, the build workflow needs to be updated to use the specified new Java version.

As the dependencies should be updated automatically, a version incampatibility concerning the dependencies is unlikely. Still, a check for compatibility is needed.

A new version of Java might be incompatible with the provided version of the maven wrapper. To update the wrapper follow the explanation of the following chapter. 

When updating the Java version, please refer to the following list of steps and make sure to have checked every step:
- [ ]  Updated version in root pom.xml
- [ ]  Update .github workflows
- [ ]  Update maven Wrapper if necessary

The SDK is not part of this project and must be installed locally on each developing computer. An uninformed update of the Java version will most likely result in many breaking development environments. When Updating the Java Version make sure to inform all involved people of the project.

## Update Maven Version

Updating the maven version is as easy as calling this command:
```shell
./mvnw wrapper:wrapper -Dmaven=x.y.z
```
where `x.y.z` stands for the version you want to install. Maven itself will make sure to install the specified version and update the wrapper.

## Update Project Version

The project version has to be updated at the following locations:
- [ ] parent `pom.xml`
- [ ] version default in `.github/workflows/build.yaml`
- [ ] various occurences in `README.md`

After that a tag with the format `v<version>` can be pushed to build and release the project.