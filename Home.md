# How to use Rope.cs

Initialize the rope in your Start() function:
***
Update the rope each frame within your Update() function:

        `ropeData.MoveNode(anchor1.position, 0);`
        `ropeData.MoveNode(anchor2.position, nodeCount-1);`
        `ropeData.UpdateNodes(nodeSpacing, gravity, friction, windForce);`