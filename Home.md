# How to use Rope.cs

Initialize the rope in your Start() function:

        
        //create rope object
        ropeData = new RopeData(nodeCount);

        //set start and end node to behave like anchors
        ropeData.SetAnchor(0, true);
        ropeData.SetAnchor(nodeCount-1, true);

Update the rope each frame within your Update() function:

        `ropeData.MoveNode(anchor1.position, 0);`
        `ropeData.MoveNode(anchor2.position, nodeCount-1);`
        `ropeData.UpdateNodes(nodeSpacing, gravity, friction, windForce);`