Welcome to the cw-programming-react wiki!

# SQL
```SQL
CREATE TABLE `users` (`
  `id` TINYINT(3) UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` CHAR(50) NULL DEFAULT NULL COLLATE 'utf8mb4_unicode_ci',
  `email` CHAR(50) NULL DEFAULT NULL COLLATE 'utf8mb4_unicode_ci',
  `password` CHAR(50) NULL DEFAULT NULL COLLATE 'utf8mb4_unicode_ci',
  `PRIMARY KEY (`id`)`
)
COLLATE='utf8mb4_unicode_ci'
ENGINE=InnoDB;
```