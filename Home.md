Welcome to the odML-HDF5-Converter wiki!

If you are at first time here, please click on "Watch" button above. This project will be added to your account page.

## For Developers

*  **Setup for contributing to this library:**
Clone the repository odML-HDF5-Converter. Inside the odML-HDF5-Converter directory, run the following commands to install maven libraries not available in the central repository:<br>
  * mvn install:install-file -Dfile=lib/EEGLoader_2.2.jar -DgroupId=cz.zcu.kiv.eeg -DartifactId=EEGLoader - Dversion=2.2 -Dpackaging=jar 
  * mvn install:install-file -Dfile=lib/nix-linux-x86_64.jar -DgroupId=org.gnode -DartifactId=nix-linux-x86_64 -Dversion=1.0 -Dpackaging=jar 
  * mvn install:install-file -Dfile=lib/odml.jar -DgroupId=odml.core -DartifactId=odml -Dversion=1.0 -Dpackaging=jar 
 
*  **Integrating in Separate Maven Project :**
Download the jar from [here](https://drive.google.com/open?id=0B_3bePvCaAtNVzhYTlpvZ0xTdGs), or create a jar file of the project, and include it in the classpath of the project. Run the following commands at the home directory of the project: 
  * mvn install:install-file -Dfile=lib/EEGLoader_2.2.jar -DgroupId=cz.zcu.kiv.eeg -DartifactId=EEGLoader - Dversion=2.2 -Dpackaging=jar 
  * mvn install:install-file -Dfile=lib/nix-linux-x86_64.jar -DgroupId=org.gnode -DartifactId=nix-linux-x86_64 -Dversion=1.0 -Dpackaging=jar 
  * mvn install:install-file -Dfile=lib/odml.jar -DgroupId=odml.core -DartifactId=odml -Dversion=1.0 -Dpackaging=jar
  * Include the following in pom.xml of the new maven project:<br>
    ``<dependency>``<br>
      ``<groupId>org.bytedeco</groupId>``<br>
      ``<artifactId>javacpp</artifactId>``<br>
      ``<version>1.1</version>``<br>
    `</dependency> `<br><br>
    `<dependency>`<br>
      `<groupId>org.jdom</groupId>`<br>
      `<artifactId>jdom</artifactId>`<br>
      `<version>1.1.3</version>`<br>
    `</dependency>`<br><br>
    `<dependency>`<br>
      `<groupId>joda-time</groupId>`<br>
      `<artifactId>joda-time</artifactId>`<br>
      `<version>2.4</version>`<br>
    `</dependency>`<br><br>
    `<dependency>`<br>
      `<groupId>org.slf4j</groupId>`<br>
      `<artifactId>slf4j-api</artifactId>`<br>
      `<version>1.7.2</version>`<br>
    `</dependency>`<br><br>
    `<dependency>`<br>
      `<groupId>org.slf4j</groupId>`<br>
      `<artifactId>slf4j-simple</artifactId>`<br>
      `<version>1.7.2</version>`<br>
    `</dependency>`<br><br>
    `<dependency>`<br>
      `<groupId>log4j</groupId>`<br>
      `<artifactId>log4j</artifactId>`<br>
      `<version>1.2.17</version>`<br>
    `</dependency>`
* Instead of downloading the dependencies, a jar file with all the dependencies included can also be downloaded from [here](https://drive.google.com/open?id=0B_3bePvCaAtNOGNBSW1DLWxyMWh6bGRGSzlZMHFQTnFEc3R3). 

*  **Usage :**
This jar has to be then added to the classpath of any project and the following call will take dataset-package containing odML metadata and raw-data and convert them to dataset in [NIX](https://github.com/G-Node/nix) format: <br>
    ``String finalConvertedFolderToBeZipped = dataProcessor.generateConvertedDataSet("EEG_ERP.zip");`` <br>
The implementation details can be found [here](https://gist.github.com/ila057/c60c70a152fb86e6f5f11230700dcd9c).



