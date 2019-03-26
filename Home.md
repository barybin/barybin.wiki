

    CREATE TABLE IF NOT EXISTS `wp_lk_kassa1` (
      `id` int unsigned NOT NULL AUTO_INCREMENT PRIMARY KEY,
      `id_user` BIGINT unsigned NOT NULL,
      `id_kassa` TINYINT unsigned NOT NULL,
      `seria` TINYINT unsigned NOT NULL,
      `machineNumber` varchar(7) NOT NULL,
      `IDdatabase` TINYINT unsigned NOT NULL,
      FOREIGN KEY (id_user) REFERENCES wp_users(ID)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;






 






SELECT Kode, Strix, sekcia, price FROM wp_lk_db WHERE wp_bd_id >= 10100000 AND wp_bd_id <= 10100016;
// 8.3.11.3034 - 8.3.11.3133


//  FOREIGN KEY (usr_id) REFERENCES usr(usr_id),
Таблица wp_lk_kassa:
 
    CREATE TABLE IF NOT EXISTS `wp_lk_kassa1` (
      `id` int unsigned NOT NULL AUTO_INCREMENT PRIMARY KEY,
      `id_user` BIGINT unsigned NOT NULL,
      `id_kassa` TINYINT unsigned NOT NULL,
      `seria` TINYINT unsigned NOT NULL,
      `machineNumber` varchar(7) NOT NULL,
      `IDdatabase` TINYINT unsigned NOT NULL,
      FOREIGN KEY (id_user) REFERENCES wp_users(ID)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;



    CREATE TABLE IF NOT EXISTS `wp_lk_kassa1` (
      `id_wp_lk_kassa` BIGINT unsigned NOT NULL AUTO_INCREMENT PRIMARY KEY,
      `id_user` BIGINT unsigned NOT NULL,
      `id_kassa` TINYINT unsigned NOT NULL,
      `user` varchar(254) NOT NULL,
      `userInn` varchar(12),
      `retailAddress` varchar(254),
      `retailPlace` varchar(96),
      `kktRegId` varchar(20),
      `InnOFD` varchar(20),
      `NameOFD` varchar(48),
      `sellerAddress` varchar(48),
      `taxationType` TINYINT unsigned,
      `dateTime` DATETIME,
      `documentKktVersion` TINYINT unsigned,
      `KKTMODE` TINYINT unsigned,
      `ADVANCEDKKTMODE` TINYINT unsigned,
      `paymentAgentType` TINYINT unsigned,
      `FPS` varchar(6),
      `synchronization` TINYINT unsigned,
      `seria` TINYINT unsigned NOT NULL,
      `machineNumber` varchar(7) NOT NULL,
      `IDdatabase` TINYINT unsigned NOT NULL,
      FOREIGN KEY (id_user) REFERENCES wp_users(ID)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
alter table wp_lk_kassa1 ADD `wp_id_firm` BigInt Unsigned;



это просто ограничение уникальности:
ALTER TABLE wp_lk_kassa1 ADD CONSTRAINT seria_machineNumber
UNIQUE (seria, machineNumber)
	


ALTER TABLE wp_lk_kassa1 ADD UNIQUE (seria, machineNumber);


SELECT * FROM `user` WHERE `u_id_grup` IN (SELECT `u_id_grup` FROM `user` GROUP BY `u_id_grup` HAVING COUNT(*) > 1)

// проверка уникальности 
SELECT count(*),userInn FROM wp_lk_kassa1 GROUP BY id_wp_lk_kassa HAVING count(*) > 1
SELECT count(*),machineNumber FROM wp_lk_kassa1 GROUP BY id_wp_lk_kassa HAVING count(*) > 1


SELECT id_wp_lk_kassa, machineNumber FROM `wp_lk_kassa1` WHERE `machineNumber` IN (SELECT `machineNumber` FROM `wp_lk_kassa1` GROUP BY `machineNumber` HAVING COUNT(*) > 1)
SELECT * FROM `wp_lk_kassa1` WHERE `machineNumber` IN (SELECT `machineNumber` FROM `wp_lk_kassa1` GROUP BY `machineNumber` HAVING COUNT(*) > 1)


UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 1 where id_wp_lk_kassa = 1000004

UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 57 where id_wp_lk_kassa = 6000002;
UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 58 where id_wp_lk_kassa = 10000001;
UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 59 where id_wp_lk_kassa = 10000002;
UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 60 where id_wp_lk_kassa = 11000001;
UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 61 where id_wp_lk_kassa = 11000002;
UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 62 where id_wp_lk_kassa = 11000003;
UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 63 where id_wp_lk_kassa = 11000004;
UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 64 where id_wp_lk_kassa = 12000001;
UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 65 where id_wp_lk_kassa = 13000002;
UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 66 where id_wp_lk_kassa = 13000003;
UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 67 where id_wp_lk_kassa = 16000001;
UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 68 where id_wp_lk_kassa = 19000002;
UPDATE `wp_lk_kassa1` SET seria = 255, machineNumber = 69 where id_wp_lk_kassa = 22000002;











// таблица wp_lk_kassaADD // Добавить ККТ

    CREATE TABLE IF NOT EXISTS `wp_lk_kassaADD` (
      `id_user` BIGINT unsigned NOT NULL AUTO_INCREMENT PRIMARY KEY,
      `user` varchar(254) NOT NULL,
      `userInn` varchar(12),
      `retailAddress` varchar(254),
      `retailPlace` varchar(96),
      `kktRegId` varchar(20),
      `InnOFD` varchar(20),
      `NameOFD` varchar(48),
      `sellerAddress` varchar(48),
      `taxationType` TINYINT unsigned,
      `dateTime` DATETIME,
      `documentKktVersion` TINYINT unsigned,
      `KKTMODE` TINYINT unsigned,
      `ADVANCEDKKTMODE` TINYINT unsigned,
      `paymentAgentType` TINYINT unsigned,
      `FPS` varchar(6),
      `synchronization` TINYINT unsigned,
      `seria` TINYINT unsigned NOT NULL,
      `machineNumber` varchar(7) NOT NULL,
      `IDdatabase` TINYINT unsigned NOT NULL,
      FOREIGN KEY (id_user) REFERENCES wp_users(ID)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

alter table wp_lk_kassaADD ADD `wp_id_firm` BigInt Unsigned;





// Добавление таблицы wp_lk_kassaADD

    CREATE TABLE IF NOT EXISTS `wp_lk_kassaADD` (
      `id_user` BIGINT unsigned NOT NULL AUTO_INCREMENT PRIMARY KEY,
      `user` varchar(254) NOT NULL,
      `userInn` varchar(12),
      `retailAddress` varchar(254),
      `retailPlace` varchar(96),
      `kktRegId` varchar(20),
      `InnOFD` varchar(20),
      `NameOFD` varchar(48),
      `sellerAddress` varchar(48),
      `taxationType` TINYINT unsigned,
      `dateTime` DATETIME,
      `documentKktVersion` TINYINT unsigned,
      `KKTMODE` TINYINT unsigned,
      `ADVANCEDKKTMODE` TINYINT unsigned,
      `paymentAgentType` TINYINT unsigned,
      `FPS` varchar(6),
      `synchronization` TINYINT unsigned,
      `seria` TINYINT unsigned,
      `machineNumber` varchar(7),
      `IDdatabase` TINYINT unsigned,
      `wp_id_firm` BigInt Unsigned
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

// рабочий запрос
INSERT INTO `wp_lk_kassaADD` (`user`, `userInn`, `retailAddress`, `retailPlace`, `kktRegId`, `sellerAddress`, `taxationType`, `dateTime`, `documentKktVersion`, `KKTMODE`, `ADVANCEDKKTMODE`, `paymentAgentType`, `FPS`, `synchronization`, `seria`, `machineNumber`, `IDdatabase`, `wp_id_firm`) VALUES ('', '', '', '', '', '', 1, '2018-06-23 10:37:22', 1, 1, 1, 1, '', 1, 1, '', 1, 1);


INSERT INTO `wp_lk_kassaADD` (`user`, `userInn`, `retailAddress`, `retailPlace`, `kktRegId`, `sellerAddress`, `taxationType`, `dateTime`, `documentKktVersion`, `KKTMODE`, `ADVANCEDKKTMODE`, `paymentAgentType`, `FPS`, `synchronization`, `seria`, `machineNumber`, `IDdatabase`, `wp_id_firm`) VALUES ('', '', '', '', '', '', 1, '2018-06-23 10:37:22', 1, 1, 1, 1, '123456', 1, 1, '1234567', 1, 1);

INSERT INTO `wp_lk_kassaADD` (`user`, `userInn`, `retailAddress`, `retailPlace`, `kktRegId`, `sellerAddress`, `taxationType`, `dateTime`, `documentKktVersion`, `KKTMODE`, `ADVANCEDKKTMODE`, `paymentAgentType`, `FPS`, `synchronization`, `seria`, `machineNumber`, `IDdatabase`, `wp_id_firm`) VALUES ('', '', '', '', '', '', 1, '2018-06-23 10:37:22', 1, 1, 1, 1, '', 1, 1, '', 1, 1);


INSERT INTO `wp_lk_kassaADD` (`user`, `userInn`, `retailAddress`, `retailPlace`, `kktRegId`, `sellerAddress`, `taxationType`, `dateTime`, `documentKktVersion`, `KKTMODE`, `ADVANCEDKKTMODE`, `paymentAgentType`, `FPS`, `synchronization`, `seria`, `machineNumber`, `IDdatabase`, `wp_id_firm`) VALUES ('', '', '', '', '', '', , '', '', '', '', '', '', '', '', '', '', '');

INSERT INTO `wp_lk_kassa1` (`id_wp_lk_kassa`, `id_user`, `id_kassa`, `user`, `userInn`, `retailAddress`, `retailPlace`, `kktRegId`, `InnOFD`, `NameOFD`, `sellerAddress`, `taxationType`, `dateTime`, `documentKktVersion`, `KKTMODE`, `ADVANCEDKKTMODE`, `paymentAgentType`, `FPS`, `synchronization`, `seria`, `machineNumber`, `IDdatabase`) VALUES (1000037, 1, 37, NAmekursk, 123456789012, kursk, kursk, 123456789012345678, 1, ИМЯ_ОФД, ya@bk.ru, 1, 2018-06-23 10:37:22, 1, 1, 1, 1, 123456, 1, 1, 1238, 3)






SELECT id_user_firm, id_user_firm, filename, Vid, Inf FROM wp_lk_firm where id_user = 1 AND wp_id_firm = 1


















// тригер wp_lk_kassaADD
DECLARE ID_users BIGINT unsigned;
CREATE TRIGGER ID AFTER INSERT
ON wp_users
BEGIN
DECLARE ID_users BIGINT unsigned;

ID_users = SELECT COUNT(DISTINCT(ID)) FROM wp_users;

INSERT INTO `wp_lk_kassaADD` (`id_user`, `user`, `userInn`, `retailAddress`, `retailPlace`, `kktRegId`, `sellerAddress`, `taxationType`, `dateTime`, `documentKktVersion`, `KKTMODE`, `ADVANCEDKKTMODE`, `paymentAgentType`, `FPS`, `synchronization`, `seria`, `machineNumber`, `IDdatabase`) VALUES (ID_users, 'NAmekursk', '123456789012', 'kursk', 'kursk', '12345678901234567890', 'ya@bk.ru', 1, '2018-06-23 10:37:22', 1, 1, 1, 1, '123456', 1, 1, '1234567', 1);
END;
NEW.ID





CREATE TRIGGER trig BEFORE INSERT ON wp_users
FOR EACH ROW
BEGIN
INSERT INTO `wp_lk_kassaADD` (`id_user`, `user`, `userInn`, `retailAddress`, `retailPlace`, `kktRegId`, `sellerAddress`, `taxationType`, `dateTime`, `documentKktVersion`, `KKTMODE`, `ADVANCEDKKTMODE`, `paymentAgentType`, `FPS`, `synchronization`, `seria`, `machineNumber`, `IDdatabase`) VALUES (4, 'NAmekursk', '123456789012', 'kursk', 'kursk', '12345678901234567890', 'ya@bk.ru', 1, '2018-06-23 10:37:22', 1, 1, 1, 1, '123456', 1, 1, '1234567', 1);
END;




CREATE TRIGGER products_before_insert BEFORE INSERT ON wp_users FOR EACH ROW BEGIN INSERT INTO `wp_lk_kassaADD` (`id_user`, `user`, `userInn`, `retailAddress`, `retailPlace`, `kktRegId`, `sellerAddress`, `taxationType`, `dateTime`, `documentKktVersion`, `KKTMODE`, `ADVANCEDKKTMODE`, `paymentAgentType`, `FPS`, `synchronization`, `seria`, `machineNumber`, `IDdatabase`) VALUES (4, 'NAmekursk', '123456789012', 'kursk', 'kursk', '12345678901234567890', 'ya@bk.ru', 1, '2018-06-23 10:37:22', 1, 1, 1, 1, '123456', 1, 1, '1234567', 1); END;



CREATE TRIGGER trig  AFTER INSERT ON wp_users
FOR EACH ROW
BEGIN
INSERT INTO wp_lk_kassaADD SET id_user = 6, user = 'NAmekursk', userInn = '123456789012', retailAddress= 'kursk', retailPlace= 'kursk', kktRegId= '12345678901234567890', sellerAddress='ya@bk.ru', taxationType=1, dateTime='2018-06-23 10:37:22', documentKktVersion=1, KKTMODE=1, ADVANCEDKKTMODE=1, paymentAgentType=1, FPS='123456', synchronization=1, seria=1, machineNumber='1234567', IDdatabase=1 ;
END;



// INSERT INTO wp_lk_kassaADD SET id_user = 5, user = 'NAmekursk', userInn = '123456789012', retailAddress= 'kursk', retailPlace= 'kursk', kktRegId= '12345678901234567890', sellerAddress='ya@bk.ru', taxationType=1, dateTime='2018-06-23 10:37:22', documentKktVersion=1, KKTMODE=1, ADVANCEDKKTMODE=1, paymentAgentType=1, FPS='123456', synchronization=1, seria=1, machineNumber='1234567', IDdatabase=1 ;










INSERT INTO `wp_lk_kassaADD` (`id_user`, `user`, `userInn`, `retailAddress`, `retailPlace`, `kktRegId`, `sellerAddress`, `taxationType`, `dateTime`, `documentKktVersion`, `KKTMODE`, `ADVANCEDKKTMODE`, `paymentAgentType`, `FPS`, `synchronization`, `seria`, `machineNumber`, `IDdatabase`) VALUES (1, 'NAmekursk', '123456789012', 'kursk', 'kursk', '12345678901234567890', 'ya@bk.ru', 1, '2018-06-23 10:37:22', 1, 1, 1, 1, '123456', 1, 1, '1234567', 1);

// SELECT COUNT(DISTINCT(id_kassa)) FROM wp_lk_kassa1 WHERE id_user = "' . $id_user . '"   ORDER BY id_kassa')






// UPDATE `wp_lk_kassaADD` SET wp_id_firm = '103' where id_user = 1








   CREATE TABLE IF NOT EXISTS `wp_test` (
      `id_wp_lk_kassa` BIGINT unsigned NOT NULL AUTO_INCREMENT PRIMARY KEY,
      `TEXT` TEXT
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;





           $id1_db = $id_user * 10000000+100000;
            $id2_db = $id_user * 10000000+200000;
            $id3_db = $id_user * 10000000+300000;
            $id4_db = $id_user * 10000000+400000;
            $id5_db = $id_user * 10000000+500000;
            $id6_db = $id_user * 10000000+600000;
            $id7_db = $id_user * 10000000+700000;
            $id8_db = $id_user * 10000000+800000;
            $id9_db = $id_user * 10000000+900000;


            // ".$id1_db."



            $INSErT = "INSERT INTO `wp_lk_db` (`wp_bd_id`, `id_user`, `IDdatabase`, `Kode`, `Strix`, `NameData`, `kolvo`, `sekcia`, `price`) VALUES (".$id1_db.", ".$id_user.", 1, 1, '', '-', 0, 0, 0), (".$id2_db.", ".$id_user.", 2, 0, '', '-', 0, 0, 0), (".$id3_db.", ".$id_user.", 3, 0, '', '-', 0, 0, 0), (".$id4_db.", ".$id_user.", 4, 0, '', '-', 0, 0, 0), (".$id5_db.", ".$id_user.", 5, 0, '', '-', 0, 0, 0), (".$id6_db.", ".$id_user.", 6, 0, '', '-', 0, 0, 0), (".$id7_db.", ".$id_user.", 7, 0, '', '-', 0, 0, 0), (".$id8_db.", ".$id_user.", 8, 0, '', '-', 0, 0, 0), (".$id9_db.", ".$id_user.", 9, 0, '', '-', 0, 0, 0) ";
            





// 
// 
// 
// 
// 
























  INSERT INTO `wp_lk_kassa1` (`id_wp_lk_kassa`, `id_user`, `id_kassa`, `user`, `userInn`, `retailAddress`, `retailPlace`, `kktRegId`, `InnOFD`, `NameOFD`, `sellerAddress`, `taxationType`, `dateTime`, `documentKktVersion`, `KKTMODE`, `ADVANCEDKKTMODE`, `paymentAgentType`, `FPS`, `synchronization`, `seria`, `machineNumber`, `IDdatabase`) VALUES (1000001, 1, 1, 'NAmekursk', '123456789012', 'kursk', 'kursk', '12345678901234567890', '123456789012', 'OFD.ru', 'ya@bk.ru', 1, '2018-06-23 10:37:22', 1, 1, 1, 1, '123456', 1, 1, '1234567', 1),  (1000002, 1, 2, 'NAmekursk', '123456789012', 'kursk', 'kursk', '12345678901234567890', '123456789012', 'OFD.ru', 'ya@bk.ru', 1, '2018-06-23 10:37:22', 1, 1, 1, 1, '111111', 1, 1, '1234568', 1);




 INSERT INTO `wp_lk_kassa1` (`id_wp_lk_kassa`, `id_user`, `id_kassa`, `user`, `userInn`, `retailAddress`, `retailPlace`, `kktRegId`, `sellerAddress`, `taxationType`, `dateTime`, `documentKktVersion`, `KKTMODE`, `ADVANCEDKKTMODE`, `paymentAgentType`, `FPS`, `synchronization`, `seria`, `machineNumber`, `IDdatabase`) VALUES (1000001, 1, 1, 'NAmekursk', '123456789012', 'kursk', 'kursk', '12345678901234567890', 'ya@bk.ru', 1, '2018-06-23 10:37:22', 1, 1, 1, 1, '123456', 1, 1, '1234567', 1),  (1000002, 1, 2, 'NAmekursk', '123456789012', 'kursk', 'kursk', '12345678901234567890', 'ya@bk.ru', 1, '2018-06-23 10:37:22', 1, 1, 1, 1, '111111', 1, 1, '1234568', 1);

















INSERT INTO `wp_lk_kassa1` (`id_wp_lk_kassa`, `id_user`, `id_kassa`, `user`, `userInn`, `retailAddress`, `retailPlace`, `kktRegId`, `InnOFD`, `NameOFD`, `sellerAddress`, `taxationType`, `dateTime`, `documentKktVersion`, `KKTMODE`, `ADVANCEDKKTMODE`, `paymentAgentType`, `FPS`, `synchronization`, `seria`, `machineNumber`, `IDdatabase`) VALUES (1000001, 1, 1, ' ', ' ', ' ', ' ', ' ', ' ', ' ', ' ', 1, ' ', 1, 1, 1, 1, ' ', 1, 1, '123', 1);








SELECT user, userInn, retailAddress, retailPlace, kktRegId, InnOFD, NameOFD, sellerAddress, taxationType, dateTime, documentKktVersion, KKTMODE, ADVANCEDKKTMODE, paymentAgentType, FPS, synchronization, seria, machineNumber, IDdatabase FROM wp_lk_kassa1 where machineNumber = 1234567 and seria = 1;



`2018-06-23 10:37:22`


SELECT distinct IDdatabase FROM wp_lk_db where id_user = 1;


SELECT * FROM wp_lk_kassa1 WHERE id_user = 1 and seria = 1 and machineNumber = '1234567';
1234567';


   INSERT INTO `wp_lk_kassa` (`id`, `id_user`, `id_kassa`, `seria`, `machineNumber`,`IDdatabase`) VALUES (1, 1, 1, 1, '1234567', 1), (2, 1, 1, 2, '1234568', 1);



   INSERT INTO `wp_lk_kassa` (`id`, `id_user`, `id_kassa`, `seria`, `machineNumber`,`IDdatabase`) VALUES (1, 10100001, 1, 2, '1234567', 1),(2, 10100001, 2, 1, '1234568', 1);







UPDATE table SET (rows) DATA ('values');
UPDATE table SET row1 = 'value1', row2 = 'value2';

UPDATE wp_lk_kassa SET id_user = 1, id_kassa = 3, seria = 2, machineNumber = '1234569', IDdatabase = 1 where id = 1;

delete wp_lk_db 



Таблица wp_lk_db:

    CREATE TABLE IF NOT EXISTS `wp_lk_db` (
      `wp_bd_id`  BIGINT unsigned NOT NULL PRIMARY KEY,
      `id_user` BIGINT unsigned NOT NULL,
      `IDdatabase` TINYINT unsigned NOT NULL,
      `Kode` SMALLINT unsigned NOT NULL,
      `Strix` varchar(13),
      `NameData` varchar(96) NOT NULL,
      `kolvo` double,
      `sekcia` TINYINT unsigned NOT NULL,
      `price` double NOT NULL,
      FOREIGN KEY (id_user) REFERENCES wp_users(ID)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;


alter table wp_lk_db CHANGE NameData NameData VARCHAR(96);


alter table wp_lk_db CHANGE kolvo kolvo double;

alter table wp_lk_db ADD `NameDatabase` varchar(180);






Таблица wp_lk_firm:

    CREATE TABLE IF NOT EXISTS `wp_lk_firm` (
      `wp_id_firm` BIGINT unsigned NOT NULL PRIMARY KEY,
      `id_user` BIGINT unsigned NOT NULL,
      `id_user_firm` TINYINT unsigned NOT NULL,
      `Vid` TINYINT unsigned NOT NULL,
      `Inf` varchar(160),
      `filename` varchar(180),
      `imageType` varchar(25),
      `size` BigInt Unsigned,
      `file` MEDIUMBLOB,
      FOREIGN KEY (id_user) REFERENCES wp_users(ID)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;



alter table wp_lk_firm ADD `filename` varchar(180);
alter table wp_lk_firm ADD `imageType` varchar(25); // fileType заменить. 

alter table wp_lk_firm ADD `size` BigInt Unsigned;










    CREATE TABLE IF NOT EXISTS `wp_lk_firm` (
      `wp_id_firm` BIGINT unsigned NOT NULL PRIMARY KEY,
      `id_user` BIGINT unsigned NOT NULL,
      `id_user_firm` TINYINT unsigned NOT NULL,
      `Vid` TINYINT unsigned NOT NULL,
      `Inf` varchar(160),
      `filename` varchar(180),
      `imageType` varchar(25),
      `size` BigInt Unsigned,
      FOREIGN KEY (id_user) REFERENCES wp_users(ID)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;



ERROR in new process creation: Resource temporarily unavailable

SELECT id_user_firm, filename, Vid, Inf FROM wp_lk_firm where id_user = 1 AND wp_id_firm = 103


INSERT INTO wp_lk_firm(wp_id_firm, id_user, id_user_firm, Vid, Inf, imageType, file)	VALUES('$wp_id_firm_first', '$id_user', '$Kode', '$Kode', '', '{$imageProperties['mime']}', '{$imgData}')"




`kolvo` float,

SELECT wp_bd_id, Kode, Strix, NameData, kolvo, sekcia, price FROM wp_lk_db where id_user = 1 and IDdatabase = 1 ORDER BY wp_bd_id

SELECT wp_bd_id, Kode, Strix, NameData, kolvo, sekcia, price FROM wp_lk_db WHERE id_user = 1 and IDdatabase = 1 and wp_bd_id > 10100000 ORDER BY wp_bd_id LIMIT 16




"SELECT wp_bd_id, Kode, Strix, NameData, kolvo, sekcia, price FROM wp_lk_db WHERE id_user = 1 and IDdatabase = 1 and wp_bd_id > 10100000 ORDER BY wp_bd_id DESC LIMIT 16";




    INSERT INTO `wp_lk_db` (`wp_bd_id`, `id_user`, `IDdatabase`, `Kode`, `Strix`, `NameData`, `kolvo`, `sekcia`, `price`) VALUES (10100001,1, 1, 1, '1234567890123', 'Tort', 10, 2, 10.10),
    (10200002, 1, 1, 2, '1234567890124', 'Tort B KBADPATE', 100, 2, 10.10);


INSERT INTO `wp_lk_db` (`wp_bd_id`, `id_user`, `IDdatabase`, `Kode`, `Strix`, `NameData`, `kolvo`, `sekcia`, `price`) VALUES (1, 1, 1, 1, '1234567890123', 'tort', 10, 2, 10.10), (2, 1, 1, 2, '1234567890123', 'B KBADPATE', 100, 2, 10.12);



    INSERT INTO `wp_lk_db` (`wp_bd_id`, `id_user`, `IDdatabase`, `Kode`, `Strix`, `NameData`, `kolvo`, `sekcia`, `price`) VALUES (20200001,1, 2, 1, '1234567890123', 'Tort', 10, 2, 10.10),    (20200002,1, 2, 2, '1234567890124', 'Tort B KBADPATE', 100, 2, 10.10);

SELECT * FROM wp_lk_db WHERE IDdatabase = 1 ORDER BY wp_bd_id 


6d6d 6573 7361 6765 200a            ..mmessage..

		020c 0002 3132 3334 3536  }x;5......123456
0x0040: 	3701 000f



09:00:03.776360 IP aleks.bary.example.com.4444 > navikur.ru.53254: Flags [P.], seq 1:194, ack 16, win 453, options [nop,nop,TS val 127150363 ecr 4128858154], length 193
	0x0000:  0015 fa81 11bf 5254 00a3 cb15 0800 4500  ......RT......E.
	0x0010:  00f5 9711 4000 4006 0551 b9bc b665 5bf0  ....@.@..Q...e[.
	0x0020:  d18e 115c d006 b410 9ba1 cb7d 6ab1 8018  ...\.......}j...
	0x0030:  01c5 9e88 0000 0101 080a 0794 291b f619  ............)...
	0x0040:  602a 4142 4201 0101 0101 0101 d001 0135  `*ABB..........5
	0x0050:  3500 00d0 0000 0000 0000 00d0 0000 0000  5...............
	0x0060:  0000 00d0 0000 4200 0000 00d0 0000 0002  ......B.........
	0x0070:  0006 8135 9401 0002 0000 0000 d000 0035  ...5...........5
	0x0080:  3500 00d0 0000 0000 0000 00d0 0000 0000  5...............
	0x0090:  0000 00d0 0000 0000 0000 00d0 0000 0002  ................
	0x00a0:  0006 8135 9402 0003 0000 0000 d000 0035  ...5...........5
	0x00b0:  3500 00d0 0000 0000 0000 00d0 0000 0000  5...............
	0x00c0:  0000 00d0 0000 0000 0000 00d0 0000 0002  ................
	0x00d0:  0006 8135 9403 0004 0000 0000 d000 0035  ...5...........5
	0x00e0:  3500 00d0 0000 0000 0000 00d0 0000 0000  5...............
	0x00f0:  0000 00d0 0000 0000 0000 00d0 0000 0002  ................
	0x0100:  0006 81             


09:00:03.774223 IP navikur.ru.53254 > aleks.bary.example.com.4444: Flags [P.], seq 1:16, ack 1, win 229, options [nop,nop,TS val 4128858154 ecr 127143086], length 15
	0x0000:  5254 00a3 cb15 0015 fa81 11bf 0800 4500  RT............E.
	0x0010:  0043 68ad 4000 3206 4267 5bf0 d18e b9bc  .Ch.@.2.Bg[.....
	0x0020:  b665 d006 115c cb7d 6aa2 b410 9ba1 8018  .e...\.}j.......
	0x0030:  00e5 c1fc 0000 0101 080a f619 602a 0794  ............`*..
	0x0040:  0cae 4865 6c6c 6f20 6974 2773 206d 6521  ..Hello.it's.me!
	0x0050:  0a 
               







                $id_user=$_POST["hide_id_user"];//1;

                $IDdatabase = $_POST["hide_IDdatabase"];


<?php

  // создание сессии
  session_start();

ini_set('session.gc_maxlifetime', 10800); //30 минут

	if( (isset($_SESSION['hide_id_user'])) || (isset($_SESSION['hide_IDdatabase']))) 
	{
 		$_SESSION['hide_id_user'] = $id_user;  			// если параметр сущесвует
 		$_SESSION['hide_IDdatabase'] = $hide_IDdatabase; 
	}
	else 
	{
 		$_SESSION['hide_id_user'] = $id_user;
 		$_SESSION['hide_IDdatabase'] = $hide_IDdatabase;
	}
 
//  $msg = "Вы посещали эту страницу ".  $_SESSION['counter'];
//  $msg .= " в текущей сессии.";
?>

<?php



?>

https://212.164.229.78/

INSERT INTO `wp_lk_db` (`wp_bd_id`, `id_user`, `IDdatabase`, `Kode`, `Strix`, `NameData`, `kolvo`, `sekcia`, `price`) VALUES (20100001, 2, 1, 1, '', '', 0, 0, 0), (20200001, 2, 2, 1, '', '', 0, 0, 0), (20300001, 2, 3, 1, '', '', 0, 0, 0), (20400001, 2, 4, 1, '', '', 0, 0, 0), (20500001, 2, 5, 1, '', '', 0, 0, 0), (20600001, 2, 6, 1, '', '', 0, 0, 0), (20700001, 2, 7, 1, '', '', 0, 0, 0), (20800001, 2, 8, 1, '', '', 0, 0, 0), (20900001, 2, 9, 1, '', '', 0, 0, 0)









INSERT INTO `wp_lk_db` (`wp_bd_id`, `id_user`, `IDdatabase`, `Kode`, `Strix`, `NameData`, `kolvo`, `sekcia`, `price`) VALUES (60100001, 6, 1, 1, '', '-', 0, 0, 0), (60200001, 6, 2, 1, '', '-', 0, 0, 0), (60300001, 6, 3, 1, '', '-', 0, 0, 0), (60400001, 6, 4, 1, 0, '-', 0, 0, 0), (60500001, 6, 5, 1, 0, '-', 0, 0, 0), (60600001, 6, 6, 1, 0, '-', 0, 0, 0), (60700001, 6, 7, 1, 0, '-', 0, 0, 0), (60800001, 6, 8, 1, 0, '-', 0, 0, 0), (60900001, 6, 9, 1, 0, '-', 0, 0, 0)





// 










'SELECT IDdatabase, wp_bd_id, NameDatabase FROM wp_lk_db where {SELECT IDdatabase, wp_bd_id, NameDatabase FROM wp_lk_db where id_user = "' . $id_user . '"} '



































































### Настройка принтера
http://ru.d-ws.biz/articles/kyocera-m2030dn-lan-scan.shtml


### сброс пароля 
https://habr.com/ru/post/54103/


Резервное копирование системы Orange Pi из eMMC в Linux
Октябрь 31, 2017 Sniffy 0 Comment Armbian, linux, eMMC, backup, dd

Чтобы сделать правильную резервную копию, систему из emmc не следует загружать. Для этого нужно загрузить образ с sd карты и запустить OPi с ним, чтобы у нас был доступ к eMMC, но он не использовался.

1 — Вставим SD карту с установленной на ней системой Armbian в OPi и запустим.

2 — Заходим под root

sudo su
1
	
sudo su

3 — Устанавим p7zip:

apt-get install p7zip
1
	
apt-get install p7zip

4 — Проверим, какое устройство является eMMC (оно должно быть mmcblk1):

cat /proc/partitions
df -h /
1
2
	
cat /proc/partitions
df -h /

5 — Создадим резервную копию сжатого eMMC:

dd if=/dev/mmcblk1 bs=10M | 7zr a -bd -t7z -m0=lzma -mx=9 -mfb=64 -md=32m -ms=on -si emmc.img.7z
1
	
dd if=/dev/mmcblk1 bs=10M | 7zr a -bd -t7z -m0=lzma -mx=9 -mfb=64 -md=32m -ms=on -si emmc.img.7z

6 — Ждем завершения процесса (во время процесса в терминале ничего не появляется, мы должны подождать …).

Как только процесс будет завершен, сжатое резервное изображение будет находиться в текущем каталоге и будет называться emmc.img.7z, резервное копирование системы можно сделать и на внешний накопитель.



### Hex Encode and Decode in C
https://nachtimwald.com/2017/09/24/hex-encode-and-decode-in-c/


### json - распарсить на bash
https://itnan.ru/post.php?c=1&p=305370


### Про Raspberry pi
 http://longlist.org/orange+pi+pc+with+uart+2+4a
###
https://pirobotblog.wordpress.com/2017/03/18/setting-up-netbeans-for-the-raspberry-pi/
###
https://micro-pi.ru/category/%D0%BC%D0%B8%D0%BD%D0%B8-%D0%BA%D0%BE%D0%BC%D0%BF%D1%8C%D1%8E%D1%82%D0%B5%D1%80%D1%8B/orange-pi/orange-pi-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B/




### New Robotics and CNC products in stock
https://olimex.wordpress.com/2018/07/19/new-robotics-and-cnc-products-in-stock/

### OpenCV 4.0
https://olimex.wordpress.com/2018/11/23/opencv-4-0-is-now-available-for-download/



## ШИФРОВАНИЕ 
### JAVA
#### Пример (Шифрование по ГОСТ 28147-89 в bouncycastle java [закрыт])
https://ru.stackoverflow.com/questions/507393/%D0%A8%D0%B8%D1%84%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BF%D0%BE-%D0%93%D0%9E%D0%A1%D0%A2-28147-89-%D0%B2-bouncycastle-java





### C
http://soft.lissi.ru/docs/lcssl_programmer_guide.pdf

http://shamancode.blogspot.com/2010/05/28147-89.html

https://github.com/LuaDist/openssl/blob/master/engines/ccgost/gost89.c

https://github.com/sbraty/GOST-28147-89

https://github.com/haneefmubarak/codefix

https://github.com/dstucrypt/em-gost







### сборка openssl на raspberry-pi3
https://raspberrypi.stackexchange.com/questions/66782/how-to-install-openssl-1-0-2-on-raspberry-pi3






### Настрока SAMBA ubuntu 18.04 desktop
1. Установка SAMBA 
Настройка Samba в Ubuntu 16.04

Начнем, как обычно, с установки. Установка Samba Ubuntu вместе со всеми необходимыми компонентами выполняется командой:

sudo apt-get install -y samba samba-common python-glade2 system-config-samba

2. Отредактировать настройки SAMBA 

nano /etc/samba/smb.conf

Добавить следующий конфигурационный параметр

client max protocol = NT1

3. Запустить Nautilus (файловый менеджер)
3.1 Ввести название ресурса

3.2 Ввести авторизационные параметры








### All in One SEO Pack - плагин для продвижения

# Open printing Linux
http://www.openprinting.org/driver/eplaser-jp/

# PHP receipt printer library for use with ESC/POS-compatible thermal and impact printers. 
https://github.com/mike42/escpos-php


# Настройка индексации WordPress сайта поисковыми системами
http://www.onwordpress.ru/index_yandex.html


# ESC/POS команды принтера (задача чекового принтера - это печать текста)
http://wiki.microinvest.su/index.php?title=ESC/POS_%D0%BA%D0%BE%D0%BC%D0%B0%D0%BD%D0%B4%D1%8B_%D0%BF%D1%80%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%B0


# SSL + GOST
#### Docker-образы с поддержкой ГОСТ-сертификатов в openssl, curl, php, nginx
http://www.pvsm.ru/nginx/277844
#### Написание HTTP-запросов с помощью Curl
http://rus-linux.net/lib.php?name=/MyLDP/internet/curlrus.html



#SSL

### SSL список поддерживаемых шифрований
##### Проверка параметров SSL/TLS-серверов с помощью nmap
nmap --script ssl-enum-ciphers -p 443 example.com
##### Получить используемые сертификаты ресурса
openssl s_client -connect www.test.lazergrafiks.ru:443 
#####  openssl s_client SSL/TLS client program 
https://www.mkssoftware.com/docs/man1/openssl_s_client.1.asp
##### Изменение удаленного сертификата с OpenSSL 
https://langui.sh/2009/03/14/checking-a-remote-certificate-chain-with-openssl/
### https://blog.yimingliu.com/2008/02/04/testing-https-with-openssl/
### GET / HTTP/1.0
### How To Use OpenSSL s_client To Check and Verify SSL/TLS Of HTTPS Webserver?
https://www.poftut.com/use-openssl-s_client-check-verify-ssltls-https-webserver/


### Проверка параметров SSL/TLS-серверов в консоли FreeBSD
https://sergeysl.ru/check-parameters-of-ssl-tls-servers-on-freebsd-console/






### I2C
https://www.raspberrypi.org/forums/viewtopic.php?t=74763
###
http://we.easyelectronics.ru/pilamaster/raspberry-pi-rabotaem-s-i2c-na-python.html
###
http://raspberrypi.ru/blog/150.html
###
https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial
###
http://tuxbabe.eu/raspalyzer.html
###
https://www.raspberrypi.org/forums/viewtopic.php?t=75033
###
http://abyz.me.uk/rpi/pigpio/python.html
###
http://codius.ru/articles/Raspberry_Pi_3_GPIO_%D0%B2%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5
###
https://github.com/joan2937/pigpio/tree/master/EXAMPLES/Python
###
https://habr.com/post/357918/
###
http://we.easyelectronics.ru/pilamaster/raspberry-pi-rabotaem-s-i2c-na-python.html










### Вебинар для разработчиков по продукции компании SIMCOM

https://docviewer.yandex.ru/view/0/?*=B0%2F0Q1pO7JAoez9fkLCB7ZUabKp7InVybCI6Imh0dHBzOi8vd3d3Lm1hY3JvZ3JvdXAucnUvZG9jcy81MjYiLCJ0aXRsZSI6IjUyNiIsInVpZCI6IjAiLCJ5dSI6Ijc1MjgzMDM0NzE1MjI5MTcxNzAiLCJub2lmcmFtZSI6dHJ1ZSwidHMiOjE1MzMyMDIyNzk4MDAsInNlcnBQYXJhbXMiOiJsYW5nPXJ1Jm5hbWU9NTI2JnRtPTE1MzMyMDIyMjgmdGxkPXJ1JnRleHQ9QVQlMjAlMkJGU0xTJTIwJTNEJTIwQyUzQSUyMCZ1cmw9aHR0cHMlM0ElMkYlMkZ3d3cubWFjcm9ncm91cC5ydSUyRmRvY3MlMkY1MjYmbHI9OCZtaW1lPXBkZiZsMTBuPXJ1JnNpZ249NWRkNWMwNjA5YjYxYzk3ZWM5ODIwMTU2ODc3YTVlY2Ima2V5bm89MCJ9&page=14&lang=ru





### Система удаленного запуска двигателя автомобиля (SIM800L + Arduino), c управлением по DTMF, и отчетами по SMS.
https://github.com/martinhol221/SIM800L_DTMF_control





### Захват рукопожатий (handshake) в Kali Linux
https://hackware.ru/?p=86








### Знакомство с гео-библиотекой S2 от Google и примеры использования
https://habr.com/company/badoo/blog/352754/&amp;utm_medium=rss&amp;utm_campaign=352754

### Конференция DEFCON 21. “Секретная жизнь SIM карт”. Эрик Батлер, Карл Кошер
https://habr.com/company/ua-hosting/blog/352268/&amp;utm_medium=rss&amp;utm_campaign=352268

### Работа с уведомлениями о событиях IOT объектов и GPS трекеров
https://habr.com/company/euler2012/blog/352020/&amp;utm_medium=rss&amp;utm_campaign=352020





### Конференция DEFCON 23. «Как я сбивал назойливый дрон соседского ребёнка». Майкл Робинсон
https://habr.com/company/ua-hosting/blog/352942/&amp;utm_medium=rss&amp;utm_campaign=352942

###
void main()
{


unsigned short Typeuser = 512;//0100
unsigned short TypeuserInn = 256;
unsigned short TyperetailAddress = 768;
unsigned short TyperetailPlace = 1024; //400
unsigned short TypekktRegId = 1280; //500
unsigned short TypeInnOFD = 1536; //600
unsigned short TypeNameOFD = 1792;//700
unsigned short TypesellerAddress = 2048; //800
unsigned short TypetaxationType = 2304; //900
unsigned short TypedateTime = 2560; //a00
unsigned short TypedocumentKktVersion = 2816; //b00
unsigned short TypeKKTMODE = 3072; //c00
unsigned short TypeADVANCEDKKTMODE = 3328; //d00
unsigned short TypepaymentAgentType = 3584; //e00
unsigned short TypeFPS = 3840; //f00



char user[144];
char userInn[12];
char retailAddress[144];
char retailPlace[48];
char kktRegId[20];
char sellerAddress[48];
unsigned char taxationType;
char dateTime[5];
char documentKktVersion;
unsigned char KKTMODE;
unsigned char ADVANCEDKKTMODE;
unsigned char paymentAgentType;
unsigned char FPS;

unsigned char CRCData;

// Type(2) длина данные


}


   #include <stdio.h>
    #include <stdlib.h>

    typedef unsigned char byte;

    //CRC-8 - based on the CRC8 formulas by Dallas/Maxim
    //code released under the therms of the GNU GPL 3.0 license
    byte CRC8(const byte *data, int len)
        {
        byte crc = 0x00;
        int i=0;
        while (len--) {

                crc ^= data[i];
//              printf("%d",i);
//              printf(" \n    %d\n",crc);
                i++;
          }
      return crc;
    }



    void main()
    {
      const byte test1[8] = {0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08};
      const byte test2[4] = {0x12, 0x34, 0x56, 0x78};
      const byte test3[7] = {76, 97, 109, 109, 101, 114, 116};

      printf("\r\n CRC8 for test1: %d  CRC8for test2: %d   CRC8for test2: %d  \r\n", CRC8(&test1[0], 8), CRC8(&test2[0], 4),  CRC8(&test3[0], 7));
    }
























https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-gitlab-on-ubuntu-16-04



### 1. `spidev SPI buffer size`

#spidev.bufsiz=32768

/etc/modprobe.d/spidev.conf
"options spidev bufsiz=32768"

/sys/module/spidev/parameters/bufsiz

### 2. Изменить скорость терминала

minicom -b 115200 -D /dev/ttyS3
minicom -b 115200 -o -D /dev/ttyS3

### 3. ulimit для контроль ресурсов

ulimit на примере ограниений пользователя game

Итак, добавим в конец /etc/profile:

if [ "$USER" = "game" ]; then
    ulimit -c 0 # Запрещаем создавать core файлы
    ulimit -d 48000 # Ограничиваем максимальный размер сегмента данных в 48 MB
    ulimit -s 8192  # Ограничиваем максимальный размер стэка в 8 MB
    ulimit -m 48000 # Ограничиваем максимальный размер резидентной части процесса (находящейся в ОЗУ) в  48 MB
    ulimit -u 64    # Ограничиваем максимальное число запущенных этим пользователем процессов.
    ulimit -n 128   # Ограничиваем максимальное число открытых файлов.
    ulimit -f 100000 # Ограничиваем максимальный размер создаваемого файла в 100 MB
    ulimit -v 100000 # Ограничиваем максимальный размер используемой виртуальной памяти в 100 MB
fi

Для просмотра текущих установок нужно набрать ulimit -a 
(http://www.opennet.ru/base/sys/ulimit_mc.txt.html)

### 5. U-boot

https://www.nxp.com/docs/en/user-guide/LITE5200BUBPG.pdf

### 6. Makefile 

obj-m := awusb.o
KDIR := /home/olimex/a20-olimex/linux-sunxi/                    # Путь где хранится исходники ядра 
PWD := $(shell pwd)

default:
        $(MAKE) -C $(KDIR) SUBDIRS=$(PWD) modules
clean:
        $(MAKE) -C $(KDIR) SUBDIRS=$(PWD) clean
        rm -rf Module.markers module.order module.sysvers

### 7. Wifi на Raspberry Pi

http://blablacode.ru/raspberry-pi/509

### 8. AT команды

http://m2msupport.net/m2msupport/tutorial-for-simcom-m2m-modules/

### 9. ADB

sudo add-apt-repository ppa:nilarimogard/webupd8
sudo apt-get update && sudo apt-get install android-tools-adb android-tools-fastboot

### 10. Backup 

Как сделать бекап разделов AllWinner A23 через ADB 
1. Заходим в командную строку (Выполнить --> вводим "cmd").
2. Вводим в командной строке: "cd C:/путь к программе adb/".
3. Что бы проверить, подключен ли наш планшет в режиме adb, вводим: "adb devices".
4. Если отобразилось что то типо этого ”20080411 device” , то вводим: "adb shell".
5. Если в планшете не установлена карта памяти установите ее желательно более 1GB.
6. Создаём папку "backup" на карте памяти: mkdir /mnt/extsd/backup
7. Смотрим список блоков на нашем планшете: cat /proc/partitions
8. Теперь приступаем к созданию бэкапа, по очереди набираем в командной строке:
dd if=/dev/block/nanda of=/mnt/extsd/backup/boot.img
dd if=/dev/block/nandb of=/mnt/extsd/backup/root.img
dd if=/dev/block/nandc of=/mnt/extsd/backup/system.img
dd if=/dev/block/nandd of=/mnt/extsd/backup/data.img
dd if=/dev/block/nandf of=/mnt/extsd/backup/recovery.img
Hа карте памяти, в папке "backup", появятся образы системы.

Bосстановлениe Allwiner a23

1. Закидываем папку "backup" на карту памяти.
2. Выполняем пункты 1,2,3,4 из "backup".
3. Теперь приступаем к восстановлению, по очереди набираем в командной строке:
dd if=/mnt/extsd/backup/boot.img of=/dev/block/nanda
dd if=/mnt/extsd/backup/root.img of=/dev/block/nandb
dd if=/mnt/extsd/backup/system.img of=/dev/block/nandc
dd if=/mnt/extsd/backup/data.img of=/dev/block/nandd
dd if=/mnt/extsd/backup/recovery.img of=/dev/block/nandf
4. Ждем загрузки файлов - это может занять довольно много времени, вытаскиваем кабель и перезагружаем планшет.


### 11
http://www.mtkfirmware.com/content/linux-commands-instructions-tools-unpacking-and-repacking-system-images-mtk-devices-ext4-and

https://www.youtube.com/watch?v=2AdI564L714

http://www.allmost.org/2012/11/how-to-allwinner-image-building-or.html

http://forum.china-iphone.ru/mtk-firmwareadapter-tool-2-0-0-5-t24506.html



### 12 SWAP file

Swap isn't usually necessary - but is recommended.
Type the following as root (login, then type sudo -i):
  cd /var and hit Return / Enter.
   dd if=/dev/zero of=swapfile bs=1M count=256 and hit Return / Enter. <-- Set 256 to be any value you wish (in Megabytes)
This will take a while - so relax.
   mkswap /var/swapfile and hit Return / Enter.
   swapon /var/swapfile and hit Return / Enter.
Finally, reboot with reboot and hit Return / Enter.
You now have a fully working SWAP file
https://www.raspberrypi.org/forums/viewtopic.php?t=46911

### 13 Команда в автозагрузку
sudo nano /etc/rc.local
#### И помещаем команды чуть выше строчки с exit 0.
#### Добавление скрипта в автозагрузку:
update-rc.d имя_в_initd defaults
#### Удаление скрипта из автозагрузки:
update-rc.d -f имя_в_initd remove

### 14
https://www.dns-shop.ru/product/b95ffbfdc33830b1/mikrokomputer-raspberry-pi-model-b/

### 15 Защищённый удалённый доступ к вашему Linux
http://static.78-165-138-78.kgts.ru/dynamic-ip-ssh-pam-dyndns-ddclient-linux-setup

nano /etc/ddclient/ddclient.conf

pid=/var/run/ddclient.pid
daemon=600
protocol=dyndns2
use=web, web=support.easydns.com/utils/get_ip.php
server=members.dyndns.org
login=ВАШЛОГИН
password=ВАШПАРОЛЬ
ВАШДОМЕН

Далее настраиваем модуль PAM: 
vim /etc/pam.d/sshd

#%PAM-1.0
auth     include        common-auth
auth     required       pam_nologin.so
account  include        common-account
password include        common-password
session  include        common-session
account  required       pam_access.so

vim /etc/security/access.conf

+ : ALL : 192.168.
+ : remote1776 : ALL
+ : nx : ALL
- : ALL : ALL

Первая строка ("+ : ALL : 192.168.") разрешает соединения со всех IP адресов локальной сети. Вторая строка ("+ : remote1776 : ALL") разрешает соединение с любых IP адресов пользователю remote1776. Третья строка  даёт пользователю nx определённые права под которым запущен NXFree. Последняя строка запрещает всё остальным.

Настраиваем SSH:
vim /etc/ssh/sshd_config

Port 16949
Protocol 2
PermitRootLogin no
MaxAuthTries 3
UsePAM yes

В первой строке мы меняем стандартный порт службы ssh на 16949 (чтоб враги не догадались:)
PermitRootLogin no - запрет на авторизацию пользователя root так же для пущёй безопасности.
MaxAuthTries 3 - допускается 3 попытки авторизации - защита от brute-force атак.
UsePAM yes - говорит SSH использовать конфигурацию PAM.

Рестартуем SSH сервер:
/etc/init.d/sshd restart

и можем удалённо соединяться: 
ssh remote1776@remotekereki.homelinux.com:16949

### установка сертификата (цифровой подписи) на приложение 

https://habrahabr.ru/post/262211/





