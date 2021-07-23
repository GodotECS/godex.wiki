When working with Godex, you may want your level uses the entities. Using the following script, it's possible to import a map and use the Godex Entities.

To do that, you have to set the below script as **Post Import Script**, as shown here:

![Screenshot from 2021-04-15 19-11-16](https://user-images.githubusercontent.com/8342599/114910777-958a2c00-9e1e-11eb-824e-3b99e34b8268.png)

This is the result:

![Screenshot from 2021-04-15 18-48-40](https://user-images.githubusercontent.com/8342599/114912197-ff570580-9e1f-11eb-91e8-5409150b40d8.png)

```gdscript
## License MIT

@tool
extends EditorScenePostImport


func post_import(scene):
	## Process the scene
	var godex_version = convert_scene_to_godex(scene)
	return godex_version


func convert_scene_to_godex(scene_root):
	if scene_root == null:
		return

	var godex_scene_root = null

	if scene_root is Node2D:
		godex_scene_root = Entity2D.new()
	else:
		godex_scene_root = Entity3D.new()

	var root = godex_scene_root
	convert_to_godex(scene_root, godex_scene_root, root)

	return godex_scene_root


func convert_to_godex(node, godex_node, root):
	if node == null or godex_node == null:
		return

	# Convert the child to Godex
	for child in node.get_children():
		var gchild = null
		if child is Node2D:
			gchild = Entity2D.new()
		else:
			gchild = Entity3D.new()

		godex_node.add_child(gchild)
		gchild.set_owner(root)
		convert_to_godex(child, gchild, root)

	# Now convert this node to Godex
	# Set the name
	godex_node.name = node.name
	# Add the child, so the Hierarchy transformation is resolved
	godex_node.add_component("Child")

	if node is Node3D:
		# Set transform
		godex_node.add_component("TransformComponent", {"transform": node.get_transform()})

		if node is MeshInstance3D:
			# Set the mesh
			godex_node.add_component("MeshComponent", {"mesh": node.mesh})
```

----

# If you want to convert only `RigidBody3D` to godex, you can use this instead:
```
# License MIT

@tool
extends EditorScenePostImport


var materials: Dictionary = {}


func _post_import(scene):
	## Process the scene
	apply_global_material(scene)

	var godex_version = convert_scene_to_godex(scene)
	return godex_version


func apply_global_material(node):
	if node == null:
		return

	if node is MeshInstance3D:
		for i in range(node.mesh.get_surface_count()):
			# Extract the material name
			var material_name = node.mesh.get("surface_" + str(i + 1) + "/name")
			var mat = search_material(material_name)
			if mat != null:
				node.mesh.surface_set_material(i, mat)
				print("Global material set for: ", material_name, " ", mat)

	for child in node.get_children():
		apply_global_material(child)


func convert_scene_to_godex(scene_root):
	if scene_root == null:
		return

	var godex_scene_root = null

	if scene_root is Node2D:
		godex_scene_root = Node2D.new()
	else:
		godex_scene_root = Node3D.new()

	var root = godex_scene_root
	convert_to_godex(scene_root, godex_scene_root, root)

	return godex_scene_root


func convert_to_godex(node, godex_node, root):
	if node == null or godex_node == null:
		return

	# Convert the child to Godex
	for child in node.get_children():
		var gchild = null
		if child is StaticBody3D:
			# Converts only RigidBody to entity.
			gchild = Entity3D.new()
		elif child is CollisionShape3D:
			# The shape are converted when the StaticBody3D is detected, nothing more to do at this point
			continue
		else:
			gchild = child.duplicate()

		godex_node.add_child(gchild)
		gchild.set_owner(root)
		convert_to_godex(child, gchild, root)

	# Now convert this node to godex
	# Set the name
	godex_node.name = node.name
	# Add the child, so the Hierarchy transformation is resolved
	godex_node.add_component("Child")

	if node is StaticBody3D:
		# Set transform
		godex_node.add_component("TransformComponent", {"transform": node.get_transform()})
		godex_node.add_component("BtRigidBody", {"body_mode": "Static"})

		# Search the CollisionShape from the child and add the shape component accordingly.
		for i in range(node.get_child_count()):
			var c = node.get_child(i)
			if c is CollisionShape3D:
				if c.shape is BoxShape3D:
					var shared_res := SharedComponentResource.new()
					shared_res.init("BtBox")
					shared_res.set("half_extents", c.shape.size * 0.5)
					godex_node.add_component("BtBox", {"resource": shared_res})
				elif c.shape is ConvexPolygonShape3D:
					var shared_res := SharedComponentResource.new()
					shared_res.init("BtConvex")
					shared_res.set("points", c.shape.points)
					godex_node.add_component("BtConvex", {"resource": shared_res})
				elif c.shape is ConcavePolygonShape3D:
					var shared_res := SharedComponentResource.new()
					shared_res.init("BtTrimesh")
					shared_res.set("faces", c.shape.get_faces())
					godex_node.add_component("BtTrimesh", {"resource": shared_res})
				else:
					print("[ERROR][GodexImporter] This shape type is not suppoerted: " + c.shape.get_class())
				
				# Shape found, nothing more to search
				break


# -------------------------------------------------------------------- Utilities


func search_material(material_name, base_dir = "res://materials") -> Material:
	if materials.has(material_name):
		return materials[material_name]

	return _search_material(material_name)


func _search_material(material_name, base_dir = "res://materials") -> Material:
	var dir = Directory.new()
	if dir.open(base_dir) == OK:

		# Search the file inside this directory
		dir.list_dir_begin()
		var file_name = dir.get_next()
		while file_name != "":
			if dir.current_is_dir() == false:
				if file_name == material_name + ".tres" or file_name == material_name + ".material":
					var mat: Material = load(base_dir + "/" + file_name)
					if mat != null:
						# This material is valid, cache it since it's likely it's reused.
						materials[material_name] = mat
						print("Material found: ", material_name, " in path: ", base_dir + "/" + file_name)
						return mat
					else:
						print("IMPORT ERROR: The material ", material_name, " is found, bu it's not valid material.")
			file_name = dir.get_next()
		dir.list_dir_end()

		# Search inside sub dirs now
		dir.list_dir_begin()
		file_name = dir.get_next()
		while file_name != "":
			if dir.current_is_dir() and file_name != "." and file_name != "..":
				var mat = _search_material(material_name, base_dir + "/" + file_name)
				if mat != null:
					return mat
			file_name = dir.get_next()
		dir.list_dir_end()

	# Nothing found
	return null
```