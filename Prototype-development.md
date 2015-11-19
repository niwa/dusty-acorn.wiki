# Initial steps
After a few discussions between NIWA scientists and the Early Childcare Education Centres (ECEC) we settled on the development of a _learning corner_ built around NIWA's [PACMAN](https://www.niwa.co.nz/atmosphere/research-projects/pacman) and explore visualisations appropriate for under 5 years old scientists.

# Feasibility test
PACMAN is a stand alone instrument that stores all its data internally but has a TTL serial communication port accessible. This port was originally intended to enable [XBee](https://en.wikipedia.org/wiki/XBee) communication through mesh networking but can be used directly as a wired link to a host computer.

The next step was to select a computer to parse the data and generate the visualisations. For this we settled on a [Raspberry Pi 2 model B](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/) running [Raspbian Jessie](https://www.raspberrypi.org/blog/raspbian-jessie-is-here/) because of its low cost, high performance, extensive development community and large software library including.

NIWA developed the first _proof-of-concept_ version of the visualisation ([check this commit](https://github.com/niwa/dusty-acorn/commit/78acd2de5a620f7225f893d143f3071a70893305) that showed the data streaming from PACMAN and illustrated some visualisation possibilities for temperature and dust data.
This feasibility test was demonstrated to the teachers of the ECEC as a way of guiding the discussion about what kind of visualisations should be progressed.
![Bare bones of Dusty-ACorn](./dusty-acorn-pre-alpha.jpg)

# Enclosure design
The main goals of the enclosure were:
- Separating the sensors making them more accessible to the children.
- Linking the physical sensors with the visualisations using children-friendly cues (colour, shapes)
- Safe to be used by small hands

The result was a rectangular profile with coloured shapes sticking out the front for each sensor. The colours were replicated on the screen by the second version of the visualisation.
![Dusty-ACorn v1](./Dusty-ACorn_prototype_4.jpg)
