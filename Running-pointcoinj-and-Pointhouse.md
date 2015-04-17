# pointcoinj and Pointhouse   
To run Pointhouse and pointcoinj, you'll need to be running Java 8. A quick check to see the version currently running on your machine is    

`
$ java -version
`   

In the event that your environment doesn't echo something along the lines of `java version "1.8_"`, then you'll need to install Java 8.

# Installing Java 8
Running the following commands will install Java 8 on your machine:   

```    
$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt-get update
$ sudo apt-get install oracle-java8-installer   
```

We'll now configure our machine's java environment with the following command:    

`
$ sudo apt-get install oracle-java8-set-default
`
 
# Installing Maven
pointcoinj and Pointhouse both use Maven to compile and build from source. Now that we have Java 8, getting maven is a snap.    

`
$ sudo apt-get install maven
`

This command will install Maven 3, which allows us to build pointcoinj and Pointhouse.

# Build pointcoinj and Pointhouse
See Pointhouse's [README.md](https://github.com/jshankman/pointhouse/blob/master/README.md)

# Kickstarting Pointcoin
We're finally ready to start crowd funding. To run the app, simply cd into your local pointhouse directly and run `$ ./pointhouse.sh`

# What's next?
You can start crowd-funding with PointCoin! If you'd like a tutorial on how to utilize the application, please refer to [Lighthouse's tutorial](https://www.vinumeris.com/lighthouse/usage). Since Pointhouse is a fork of Ligthouse with slight modifications to fit the PointCoin network, the usage walk-through presented is exactly the same!