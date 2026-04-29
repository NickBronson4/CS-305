The client was Artemis Financial and there requirement was to add security to their data in transit to protect customer data. This was accomplished by adding 
encryption using a hash function and verifying with a checksum. One thing that I think I did well was refactoring the code to include the hash functions and
successful checksum verification to ensure our data was being encrypted. Secure coding is a must in any development setting to actively prevent against data
breaches, maintaining customer trust, and reduces the cost of refactoring code post release to patch vulnerabilities. One part of the vulnerability assessment 
that I find to be of great use is the implementation of a dependency check. It helps to ensure that any possible vulnerable dependencies are caught and the fix
to ensure you are using the most secure version of whatever dependencies you are using. I refactored the code to increase security by adding a hashing function 
to encrypt data using SHA-256 encryption. SHA-256 is the current gold standard for encrypting data and is nearly impossible to break. After I refactored code,
I made sure to run a second dependency check to ensure that no new vulnerabilities were produced in the process. One of the main resources I used were the Maven 
dependency check tool which is great for checking if there are any potential vulnerabilities in code by checking the code itself and any dependencies being utilized.
Out of the assignment, I would show employers the refactored code and the use of the dependency check tool to showcase to employers that I not only know how to code, 
but I am also able to ensure that secure coding practices are being followed. 
