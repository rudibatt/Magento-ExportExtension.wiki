_Disclosure: This documentation was created by best knowledge without testing it. Please create an issue if you find a bug._ 

After installing the extension, add the following action to your **advanced data flow profile** and change the values as you wish to use the single features of this extension. The XML comments should help you to make the right decisions.

    <action type="omikron/exportextension" method="unparse">
        <!-- set to "true" to activate the export of the category path for each product
             default: false -->
        <var name="add_categories">false</var>
        
        <!-- set to "true" to remove line breaks from all values of each product
             default: false -->
        <var name="remove_line_breaks">false</var>
        
        <!-- set to "true" to remove html tags from all values of each product
             default: false -->
        <var name="remove_html_tags">false</var>
        
        <!-- define a field name, to export the detail link url of the products into it 
             default: <none> -->
        <var name="add_absolute_url_to_field">wished_url_field_name</var>
        
        <!-- define a field name, to export the image urls of the products into it
             default: <none> -->
        <var name="add_image_url_to_field">wished_image_field_name</var>
        
        <!-- the following values are only used, if the export of categories is active -->
        <!-- an export field name can be specified
             default: categories -->
        <var name="category_field_name">wished_category_field_name</var>
        
        <!-- specifies the delimiter string, that should be used to separate the category names of each category level
             default: #-->
        <var name="category_delimiter">#</var>
        
        <!-- if a product is assigned to several categories (=category-paths), this delimiter is used to separate them
             default: > -->
        <var name="category_path_delimiter">&lt;</var>
        
        <!-- specify which is the first category level to export (at Magento category level 0 is "root" per default, which
             would be omited when using value 1)
             default: 1 -->
        <var name="category_first_level">1</var>
    </action>