### Can activate the plugin without any error

**Test Steps**

1. Download the Plugin zip from the [Github](https://github.com/10up/insert-special-characters/releases)
2. Install the plugin zip in the Plugin Uploader screen of the store

**Expected Result:**

The plugin should be installed and activated without any error or trouble.

---

### Insert Special Characters in various block
Special characters should work in various blocks like paragraphs , Headings, etc..


**Test steps:**

1. Login with wp-admin
1. Create new post
1. Add paragraph block 
1. Select any character Click on the down arrow and select Special Characters

**Expected Result:**

1. The special characters should be inserted correctly in the Paragraph block.
1. The characters should display properly in the editor and in the preview.
1. The same behavior should be observed when special characters are inserted into other block types, such as Headings, Lists, etc.

<details>
  <summary>Screenshot</summary>

<img width="839" alt="image" src="https://github.com/user-attachments/assets/c244e98a-79db-428e-a1fe-443cb973f324">

</details>

---

### Filter/Search different types of Special Characters
There are different types of filters the user can apply and characters will appear based on which filter is applied

**Test steps:**

1. Login with wp-admin
1. Create a new post
1. Add paragraph block 
1. Select any character Click on the down arrow and select Special Characters filter like Misc, Currency, etc..
1. Publish a post


**Expected Result:**

1. When a filter (e.g., Miscellaneous, Currency, Symbols) is applied, only the relevant special characters should be displayed in the character.
1. Users should be able to insert these filtered special characters into the Paragraph block without any issues.

---

