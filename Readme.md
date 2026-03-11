# GeoGears

A Blender Geometry Nodes implementation of a spur gear (a.k.a. pinion) with an involute tooth profile.

The gear is generated in a manner that is very similar to how a real gear would be manufactured on a CNC machine in a process called `hobbing`: We literally take a blank cylinder and carve out a tooth shape with a boolean operation, then rotate the blank a bit and move the tooth shaped cutter and apply a boolean again. These actions are then repeated until we have a full tooth profile, which is the replicated and joind for as many teeth there are on the gear.

## Blend files

- [GeoGears.blend](/GeoGears.blend) Contains the node group
- [GeoGearsDemo.blend](/GeoGearsDemo.blend) Contains some material used to create the demo video

## Video and documentation

t.b.d.

## License

The code for the geometry nodes and the demo are released under a GPL v 3 license.
