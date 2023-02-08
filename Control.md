**Control**

A python class that let's you create and edit rigging and animation controls

**Basic Usage:**

```python
from ninja_maya_tools.rigging.controls import control as con

conObject = con.Control()
conObject.create(shape_type='circle', name='circle_ctrl')

# same thing, just a different way
data = dict(
	shape_type='star',
	name='star_ctrl'
)
conObject = con.Control()
conObject.create(**data)
```

Transforming the Shapes - to offset the position, orientation and scale of the shape components
```python
from ninja_maya_tools.rigging.controls import control as con

data = dict(
	scale_values = [3, 4, 5],
    rotate_values = [45, 0, 0],
    translate_values = [0, 1, 0],
)
conObject = con.Control()
conObject.create(name='box_control', shape_type='box', **data)
```

Setting Shape Color by Index
```python
from ninja_maya_tools.rigging.controls import control as con

conObject = con.Control()
conObject.create(shape_type='sphere', name='sphere_con', index_color=13)
```

Setting Shape Color by RGB values
```python
from ninja_maya_tools.rigging.controls import control as con

conObject = con.Control()
conObject.create(shape_type='plane', name='plane_ctrl', rgb_color=[0.3, 1.0, 0.6])
```

Setting the Line Width
```python
from ninja_maya_tools.rigging.controls import control as con

conObject = con.Control()
conObject.create(shape_type='gear', name='gear_ctrl', line_width=2)
```

Creating Multiple Shapes under one Transform
```python
from ninja_maya_tools.rigging.controls import control as con

# this will create three different shapes under on control transform, each shape will have it's own transform, color and line width values
shapes_data = [
	dict(
		shape_type='circle',
		scale_values = [3, 4, 5],
		index_color=13
	),
	dict(
		shape_type='box',
		rotate_values = [45, 0, 0],
		translate_values = [0, 1, 0],
		line_width=2
	),
	dict(
		shape_type='star',
		rgb_color=[0.3, 1.0, 0.6]
	)
]
conObject = con.Control()
conObject.create(multi_shapes=shapes_data, name='multi_shape_ctrl')
```

Getting a list of all the available shape types
```python
from ninja_maya_tools.rigging.controls import control as con

con.list_shape_types()
```
