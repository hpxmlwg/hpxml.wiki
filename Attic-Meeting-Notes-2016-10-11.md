# Attics in HPXML

## Issues with Measures and Attics

Most have pre- and post-Rvalue requirements for attic insulation. If you have more than one attic space, you have to apply the rules to each. If you have an enclosed cavity vs. open blow insulation there's no way to tell. We'd need to know the difference in construction types. - Kyle Archie

It would be nice to describe one big measure with sub measures. - Brandon Gallagher

It would probably be best to handle these issues on the measures discussion, since they're more general than attic measures.

## Attic and Roof Element Organization

[![Attic Element](http://hpxmlwg.github.io/hpxml/schemadoc/hpxml-2.2.0/img/BaseElements_xsd_Element_Attic_1.jpeg)](http://hpxmlwg.github.io/hpxml/schemadoc/hpxml-2.2.0/BaseElements_xsd.html#Enclosure_Enclosure_AtticAndRoof_Enclosure_Enclosure_AtticAndRoof_Attics_Attic)

[![Roof Element](http://hpxmlwg.github.io/hpxml/schemadoc/hpxml-2.2.0/img/BaseElements_xsd_Element_Roof.jpeg)](http://hpxmlwg.github.io/hpxml/schemadoc/hpxml-2.2.0/BaseElements_xsd.html#Enclosure_Enclosure_AtticAndRoof_Enclosure_Enclosure_AtticAndRoof_Roofs_Roof)

### Knee Walls

[#102 Discuss knee walls as Attic section rather than Walls](https://github.com/hpxmlwg/hpxml/issues/102)

Pretty solid agreement that they should be moved from the `Enclosure/Walls/Wall` node into the `Attic`.

### Attics as a space

One comment (Gamaliel, I think) that got some traction was that we should make attics more like foundations in HPXML where it's more of a space and you define the surfaces of that space. We're halfway there at this point.

### Other Attic Hopes and Dreams

- [#28 Allow multiple Attic Floor Insulation and Attic Roof Insulation nodes](https://github.com/hpxmlwg/hpxml/issues/28)
- Add thermal boundary as a boolean to different surfaces. 
- Moving thermal boundary on cape cod attics from knee walls to slope. Or just being able to do cape cod.

## Action Items
- [ ] Noel: Come up with a straw man
- [ ] Gamaliel: going to send some HPXML files.
- [ ] Set up meeting with Brandon to see interface.


### Some context from Ted Kidd:
- http://eesny.blogspot.com/2012_02_01_archive.html
- http://eesny.blogspot.com/2012/03/conversations-with-bryan-32312.html
- http://energysmartohio.com/blog/one-knob-pt-2-of-4-low-hanging-fruit-fallacy
