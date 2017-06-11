# Chức năng quản lý trường dữ liệu

```sql
CREATE TABLE IF NOT EXISTS nv4_vi_work_schedules_field (
 fid mediumint(8) NOT NULL AUTO_INCREMENT,
 field varchar(25) NOT NULL,
 weight int(10) unsigned NOT NULL DEFAULT '1',
 field_type enum('number','date','textbox','textarea','editor','select','radio','checkbox','multiselect') NOT NULL DEFAULT 'textbox',
 field_choices text NOT NULL,
 sql_choices text NOT NULL,
 match_type enum('none','alphanumeric','email','url','regex','callback') NOT NULL DEFAULT 'none',
 match_regex varchar(250) NOT NULL DEFAULT '',
 func_callback varchar(75) NOT NULL DEFAULT '',
 min_length int(11) NOT NULL DEFAULT '0',
 max_length bigint(20) unsigned NOT NULL DEFAULT '0',
 required tinyint(3) unsigned NOT NULL DEFAULT '0',
 show_addedit tinyint(3) unsigned NOT NULL DEFAULT '0' COMMENT 'Hiển thị tại trang thêm sửa',
 show_website tinyint(3) unsigned NOT NULL DEFAULT '0' COMMENT 'Hiển thị cho người xem website',
 show_manager tinyint(3) unsigned NOT NULL DEFAULT '0' COMMENT 'Hiển thị ở trang quản lý',
 class varchar(50) NOT NULL DEFAULT '',
 language text NOT NULL,
 default_value varchar(255) NOT NULL DEFAULT '',
 PRIMARY KEY (fid),
 UNIQUE KEY field (field)
) ENGINE=MyISAM;
```