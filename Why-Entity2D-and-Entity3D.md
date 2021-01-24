If you know ECS, this setup may sound strange to you, and indeed it's strange. The entities don't have type.

The `Entity` should just extend `Node`, and we should not have two versions: however, I would not be able to add the gizmos. To add a new 3D gizmo on the Godot Editor, it's necessary that the node for which this gizmo is created extends the `Node3D` (same for 2D). 

Change the editor, so that any node type can add a 3D (2D) gizmo, is possible and easy. However, the process to upstream this change require time, so to speed up the process and so be able to already use the Gizmos I've decided to go this route: Have `Entity3D` and `Entity2D`.

While this solution is not conceptually correct, it works and doesn't constraint (or forces) anything. So bear in mind that there is no difference between those, _and in future this will be improved_.