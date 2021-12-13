You can download the snapshot distributions from the CI/CD pipeline. For this, please go to the [Actions](https://github.com/amitjoy/osgifx/actions) tab and click on the latest CI build and you will find all the distributions for respective platforms from the `Artifacts` section.

### Important Notes

Once the application is installed, you will need to change the permission of the application to `777` or change the ownership, otherwise, the OSGi framework will not be able to create the required directories inside it.