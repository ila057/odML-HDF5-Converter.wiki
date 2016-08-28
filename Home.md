Welcome to the odML-HDF5-Converter wiki!

If you are at first time here, please click on "Watch" button above. This project will be added to your account page.

## For Developers

*  **Setup :**
Clone the project, and in the project home, run the following commands to install maven libraries not available in the central repository:<br>
  * mvn install:install-file -Dfile=lib/EEGLoader_2.2.jar -DgroupId=cz.zcu.kiv.eeg -DartifactId=EEGLoader - Dversion=2.2 -Dpackaging=jar 
  * mvn install:install-file -Dfile=lib/nix-linux-x86_64.jar -DgroupId=org.gnode -DartifactId=nix-linux-x86_64 -Dversion=1.0 -Dpackaging=jar 
  * mvn install:install-file -Dfile=lib/odml.jar -DgroupId=odml.core -DartifactId=odml -Dversion=1.0 -Dpackaging=jar  

*  **Usage : **
The following call will take dataset-package containing odML metadata and raw-data and convert them to dataset in [NIX](https://github.com/G-Node/nix) format:
    ``String finalConvertedFolderToBeZipped = dataProcessor.generateConvertedDataSet("EEG_ERP.zip");``
The implementation details can be found [here](https://gist.github.com/ila057/c60c70a152fb86e6f5f11230700dcd9c)
*  ** Integrating in Separate Maven Project :** 
Download the jar from here, or create a jar file of the project, and include it in the classpath of the project. Run the following commands at the home directory of the project: 
  * mvn install:install-file -Dfile=lib/EEGLoader_2.2.jar -DgroupId=cz.zcu.kiv.eeg -DartifactId=EEGLoader - Dversion=2.2 -Dpackaging=jar 
  * mvn install:install-file -Dfile=lib/nix-linux-x86_64.jar -DgroupId=org.gnode -DartifactId=nix-linux-x86_64 -Dversion=1.0 -Dpackaging=jar 
  * mvn install:install-file -Dfile=lib/odml.jar -DgroupId=odml.core -DartifactId=odml -Dversion=1.0 -Dpackaging=jar
  * Include the following in pom.xml of the new maven project:
    ``<dependency>``<br>
      ``<groupId>org.bytedeco</groupId>``<br>
      ``<artifactId>javacpp</artifactId>``
      ``<version>1.1</version>``
    `</dependency> `
    `<dependency>`
      `<groupId>org.jdom</groupId>`
      `<artifactId>jdom</artifactId>`
      `<version>1.1.3</version>`
    `</dependency>`
    `<dependency>`
      `<groupId>joda-time</groupId>`
      `<artifactId>joda-time</artifactId>`
      `<version>2.4</version>`
    `</dependency>`
    `<dependency>`
      `<groupId>org.slf4j</groupId>`
      `<artifactId>slf4j-api</artifactId>`
      `<version>1.7.2</version>`
    `</dependency>`
    `<dependency>`
      `<groupId>org.slf4j</groupId>`
      `<artifactId>slf4j-simple</artifactId>`
      `<version>1.7.2</version>`
    `</dependency>`
    `<dependency>`
      `<groupId>log4j</groupId>`
      `<artifactId>log4j</artifactId>`
      `<version>1.2.17</version>`
    `</dependency>`
* Instead of downloading the dependencies, a jar file with all the dependencies included can also be downloaded from here. This jar can then be added to the classpath of any project and the odML metadata and raw data can be converted using the call:
     ``String finalConvertedFolderToBeZipped = dataProcessor.generateConvertedDataSet("EEG_ERP.zip");``

Find detailed information about the project here : https://gist.github.com/ila057/c60c70a152fb86e6f5f11230700dcd9c



