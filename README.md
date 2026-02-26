//WEB AUTOMATION PROJECT TO VERIFIES & VALIDATES ELEMENTS OF AN INVENTORY FORM ON NDOSI WEBSITE

USING SELENIUM WEB DRIVER & TESTNG FRAMEWORKS

DESIGN STRUCTURE WILL BE BASED ON PAGE OBJECT MODEL ARCHITECTURE using JAVA LANGUAGE  -  To enhance test maintainability.

The correct flow is to start at the login page, perform authentication, and then validate the inventory page.

Here is a clean, structured way to build this in Java using the Page Object Model.

1. Project Setup & Dependencies
The Java project includes the necessary Selenium and TestNG/JUnit dependencies using Maven

/**
 <dependencies>
        <!-- Source: https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java -->
        <dependency>
            <groupId>org.seleniumhq.selenium</groupId>
            <artifactId>selenium-java</artifactId>
            <version>4.40.0</version>
            <scope>compile</scope>
        </dependency>

        <!-- Source: https://mvnrepository.com/artifact/org.testng/testng -->
        <dependency>
            <groupId>org.testng</groupId>
            <artifactId>testng</artifactId>
            <version>7.12.0</version>
            <scope>test</scope>
        </dependency>
        <!-- Source: https://mvnrepository.com/artifact/io.github.bonigarcia/webdrivermanager -->
        
  </dependencies>
  
**/
    

