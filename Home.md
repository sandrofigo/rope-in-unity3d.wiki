# How to use Rope.cs

Initialize the rope in your Start() function:

```ruby
//create rope object
ropeData = new RopeData(nodeCount); 
//set start and end node to behave like anchors
ropeData.SetAnchor(0, true);
ropeData.SetAnchor(nodeCount-1, true);
```

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

***
Update the rope each frame within your Update() function:

        `ropeData.MoveNode(anchor1.position, 0);`
        `ropeData.MoveNode(anchor2.position, nodeCount-1);`
        `ropeData.UpdateNodes(nodeSpacing, gravity, friction, windForce);`