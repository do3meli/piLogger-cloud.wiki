#MySQL Database Schema
The piLogger-Cloud requires MySQL to store all meta information for the sensor measurements. The structure of these tables is shown below.

**user table:**
```
CREATE TABLE IF NOT EXISTS `piCloudDB`.`user` (
  `uid` INT(11) NOT NULL AUTO_INCREMENT,
  `username` VARCHAR(64) NULL DEFAULT NULL,
  `authtoken` VARCHAR(32) NULL DEFAULT NULL,
  PRIMARY KEY (`uid`),
  UNIQUE INDEX `username_UNIQUE` (`username` ASC))
```
**cockpitview table:**
```
CREATE TABLE IF NOT EXISTS `piCloudDB`.`cockpitview` (
  `cvid` INT(11) NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NULL DEFAULT NULL,
  `owner` INT(11) NULL DEFAULT NULL,
  PRIMARY KEY (`cvid`),
  UNIQUE INDEX `name_UNIQUE` (`name` ASC),
  INDEX `owner_idx` (`owner` ASC),
  CONSTRAINT `cockpitowner` FOREIGN KEY (`owner`) REFERENCES `piCloudDB`.`user` (`uid`))
```
**device table:**
```
CREATE TABLE IF NOT EXISTS `piCloudDB`.`device` (
  `did` INT(11) NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NULL DEFAULT NULL,
  `identifier` VARCHAR(45) NOT NULL,
  `owner` INT(11) NOT NULL,
  PRIMARY KEY (`did`),
  UNIQUE INDEX `identifier_UNIQUE` (`identifier` ASC),
  INDEX `owner_idx` (`owner` ASC),
  CONSTRAINT `owner` FOREIGN KEY (`owner`) REFERENCES `piCloudDB`.`user` (`uid`))
```
**graph table:**
```
CREATE TABLE IF NOT EXISTS `piCloudDB`.`graph` (
  `gid` INT(11) NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NULL DEFAULT NULL,
  `dataSinceDays` INT(11) NOT NULL,
  `view` INT(11) NULL DEFAULT NULL,
  PRIMARY KEY (`gid`),
  UNIQUE INDEX `name_UNIQUE` (`name` ASC),
  INDEX `view_idx` (`view` ASC),
  CONSTRAINT `view` FOREIGN KEY (`view`) REFERENCES `piCloudDB`.`cockpitview` (`cvid`))
```
**sensor table:**
```
CREATE TABLE IF NOT EXISTS `piCloudDB`.`sensor` (
  `sid` INT(11) NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NULL DEFAULT NULL,
  `type` VARCHAR(45) NULL DEFAULT NULL,
  `identifier` VARCHAR(45) NOT NULL,
  `attached` INT(11) NOT NULL,
  PRIMARY KEY (`sid`),
  UNIQUE INDEX `UNIQUE_sensor` (`identifier` ASC, `attached` ASC),
  UNIQUE INDEX `identifier_UNIQUE` (`identifier` ASC),
  INDEX `attached_idx` (`attached` ASC),
  CONSTRAINT `attached` FOREIGN KEY (`attached`) REFERENCES `piCloudDB`.`device` (`did`))
```
**sensor2graph table:**
```
CREATE TABLE IF NOT EXISTS `piCloudDB`.`sensor2graph` (
  `sensor` INT(11) NOT NULL,
  `graph` INT(11) NOT NULL,
  PRIMARY KEY (`sensor`, `graph`),
  INDEX `graph_idx` (`graph` ASC),
  CONSTRAINT `graph` FOREIGN KEY (`graph`) REFERENCES `piCloudDB`.`graph` (`gid`),
  CONSTRAINT `sensor` FOREIGN KEY (`sensor`) REFERENCES `piCloudDB`.`sensor` (`sid`))
```
**graph2view table:**
```
CREATE TABLE IF NOT EXISTS `piCloudDB`.`graph2view` (
  `graph` INT(11) NOT NULL,
  `view` INT(11) NOT NULL,
  PRIMARY KEY (`graph`, `view`),
  INDEX `graph2view_idx` (`graph` ASC),
  CONSTRAINT `graph2view_graph` FOREIGN KEY (`graph`) REFERENCES `piCloudDB`.`graph` (`gid`),
  CONSTRAINT `graph2view_view` FOREIGN KEY (`view`) REFERENCES `piCloudDB`.`cockpitview` (`cvid`))
```