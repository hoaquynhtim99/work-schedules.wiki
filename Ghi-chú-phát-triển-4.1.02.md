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

Sao chép các cấu hình sau sang trường dữ liệu và xóa đi cho các module của các ngôn ngữ

```php
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'display_element', '1')";
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'display_location', '1')";
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'display_host', '1')";
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'display_note', '0')";

$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'require_element', '1')";
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'require_location', '1')";
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'require_host', '1')";
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'require_note', '0')";
```

```sql
DELETE FROM `nv4_config` WHERE `lang`='vi' AND `module`='work-schedules' AND `config_name` IN('display_element', 'display_location', 'display_host', 'display_note');
DELETE FROM `nv4_config` WHERE `lang`='vi' AND `module`='work-schedules' AND `config_name` IN('require_element', 'require_location', 'require_host', 'require_note');
```

### Di chuyển các cột

```sql
ALTER TABLE `nv4_vi_work_schedules_rows` CHANGE `e_content` `e_content` MEDIUMTEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL COMMENT 'Nội dung sự kiện' AFTER `highlights`;
ALTER TABLE `nv4_vi_work_schedules_rows` CHANGE `e_element` `e_element` MEDIUMTEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL COMMENT 'Thành phần' AFTER `e_content`;
ALTER TABLE `nv4_vi_work_schedules_rows` CHANGE `e_location` `e_location` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'Địa điểm' AFTER `e_element`;
ALTER TABLE `nv4_vi_work_schedules_rows` CHANGE `e_host` `e_host` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'Chủ trì' AFTER `e_location`;
ALTER TABLE `nv4_vi_work_schedules_rows` CHANGE `e_note` `e_note` MEDIUMTEXT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL COMMENT 'Ghi chú' AFTER `e_host`;
```

# Xóa funcs thừa

edit.php

# Thêm một số cấu hình

```php
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'show_navweek', '1')";
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'show_textweek', '0')";
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'show_btntool', '1')";
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'html_infotop', '')";
```