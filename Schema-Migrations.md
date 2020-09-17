Here's the process any time you want to update the sqlite column headers.

First, write out a document of all the changes you want to make.  On each line:

If you want to add a new column, use this
```sql
ALTER TABLE `table_name` ADD `column_name` data_type;
```

If you want to add a rename/change the datatype of a column, use this
```sql
ALTER TABLE `table_name` CHANGE `old_name` `new_name` data_type;
```

If you want to add a delete a column, use this
```sql
ALTER TABLE `table_name` DROP COLUMN `column_name`;
```

Here is an example:
```sql
ALTER TABLE `active_skill_tags` CHANGE `name_jp` `name_ja` text NOT NULL;
ALTER TABLE `dungeon_type` CHANGE `tdt_name_jp` `tdt_name_ja` varchar(29);
ALTER TABLE `monsters` ADD `pronunciation_jp` `pronunciation_ja` text NOT NULL;
ALTER TABLE `schedule` DROP COLUMN `legacy_data`;
```

After you've compiled all of the changes you want to make, open up your sql client by running `mysql` in your terminal prompt, and just paste in all of the commands.

