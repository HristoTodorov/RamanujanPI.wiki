Welcome to the RamanujanPI wiki!
This program compute the pi constant using the Ramanujan's series.
In order to use this program you need to have the following things:
1. JAVA 8 (up to the last update 94)
2. Maven v3.3.9
3. Internet connectivity

If you want to run this program go to the main directory of the project and run
`mvn clean install` - this will make a clean and will build the program
After that go to <FDH>/path_to_program/**target** and run the following:
`java -cp *.jar;/absolute/path/to/.m2/repository/common-cli/common-cli/1.3.1/common-cli.jar com.rsa.impl.PiResult`
