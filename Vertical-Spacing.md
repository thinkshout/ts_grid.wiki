Establishing the vertical relationship between all elements can be a tricky one, but it doesn’t need to be. Vertical spacing rules can be assigned by using classes (or sass extends, if necessary) provided designs have consistent spacing rules throughout the site. For example, we have a Friendly, Unfriendly and Lovey spacing system that works well for us. Here’s a link to our [`layout/_vertical-spacing.scss`](https://bit.ly/2Q1Wt74) file for reference.

Friendly blocks are themed to stack one after the other with space between them that equals the space of the gutters between the columns on the design, like so (screenshot from HSUS): 
![](https://user-images.githubusercontent.com/6893715/69563426-ee290280-0f65-11ea-949b-142b08fff250.png)

Unfriendly blocks are themed to provide even more space between stacked elements than the friendly blocks. Here are some elements from your site’s designs that might receive an “unfriendly-block” class (screenshot from WFW):
![](https://user-images.githubusercontent.com/6893715/69567111-81196b00-0f6d-11ea-8280-8abf1b77779f.png)

Lovey blocks are themed to stack together with no space between them (screenshot from HSUS):
![](https://user-images.githubusercontent.com/6893715/69563554-2e888080-0f66-11ea-8c2b-a85475a47d71.png)

If an Unfriendly block follows a Friendly block, the space between the two is reduced by the amount assigned to the gutter variable:
![](https://user-images.githubusercontent.com/6893715/69562750-ace42300-0f64-11ea-9fed-b0de38a48c1f.jpg)

If an Unfriendly block follows a Lovey block, equal space is kept on either side of the Unfriendly block:

![](https://user-images.githubusercontent.com/6893715/69562749-ace42300-0f64-11ea-8305-5f602ca71d6b.jpg)

A Friendly block follows a Lovey block is themed like so:
![](https://user-images.githubusercontent.com/6893715/69562748-ace42300-0f64-11ea-8e91-b29c752dbdc9.jpg)

Lastly, Lovey blocks following Friendly blocks stack like this:
![](https://user-images.githubusercontent.com/6893715/69562747-ace42300-0f64-11ea-8cd6-7d4c73bd1b32.jpg)
