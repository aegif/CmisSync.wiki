To run the CmisSync unit tests:

1. Create file `SparkleShare/TestLibrary/test-servers.json` as explained in the header of [CmisSyncTest.cs](https://github.com/nicolas-raoul/CmisSync/blob/master/SparkleShare/TestLibrary/CmisSyncTests.cs)
1. Compile the CmisSync solution.
2. Download [xUnit](http://xunit.codeplex.com/wikipage?title=HowToInstall) and uncompress it.
3. Run `xunit.clr4.x86.exe` (even if you are on a 64bit machine).
4. A GUI will open, click `Assembly > Open`.
5. Choose `CmisSync/SparkleShare/TestLibrary/bin/Debug/TestLibrary.dll`.
6. Press "Run all".