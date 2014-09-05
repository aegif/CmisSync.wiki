To run the CmisSync unit tests:

1. Create file `SparkleShare/TestLibrary/test-servers.json` as explained in the header of [CmisSyncTest.cs](https://github.com/nicolas-raoul/CmisSync/blob/master/SparkleShare/TestLibrary/CmisSyncTests.cs)
2. Compile the CmisSync solution.
3. Run NUnit.


***

It is also always a good idea to test manually:

- On the server:
    - At the root of the synchronized folder:
        - Create/Rename/Modify/Delete a file
        - Create/Rename/Delete a folder
        - Delete a folder containing a folder and a file
    - In a subfolder of the synchronized folder:
        - Create/Rename/Modify/Delete a file
        - Create/Rename/Delete a folder
        - Delete a folder containing a folder and a file
- On the local client computer:
    - At the root of the synchronized folder:
        - Create/Rename/Modify/Delete a file
        - Create/Rename/Delete a folder
        - Delete a folder containing a folder and a file
    - In a subfolder of the synchronized folder:
        - Create/Rename/Modify/Delete a file
        - Create/Rename/Delete a folder
        - Delete a folder containing a folder and a file