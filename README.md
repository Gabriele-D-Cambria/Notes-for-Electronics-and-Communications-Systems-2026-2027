# Notes for Electronics and Communications Systems A.Y. 2026-2027

These are _Electronics and Communications Systems_
_2026-2027_ course from University of Pisa.
For an optimal visualization, styling, math formulas rendering
and navigation links, consult the online version available at
[GitHub Pages](https://gabriele-d-cambria.github.io/Notes-for-Electronics-and-Communications-Systems-2026-2027).

## 📚 Course Info

**Professors:**

- **Luca Fanucci**: (Electronics)
  - Phone: 347 5013837
  - Email: [luca.fanucci@unipi.it](luca.fanucci@unipi.it)

- **Marco Moretti**: (Communications Systems)
  - Email: [marco.moretti@unipi.it](marco.moretti@unipi.it)

- **Pietro Nannipieri**:
  - Phone +39 050 2217625
  - Email: [pietro.nannipieri@unipi.it](pietro.nannipieri@unipi.it)

- **Tommaso Bocchi** (Phd Strudent):
  - Phone: +39 050 2217625
  - Email: [tommaso.bocchi@phd.unipi.it](tommaso.bocchi@phd.unipi.it)

No fixed office hours, only by appointment.

**Bibliografy:**

- **Electronics** ([http://icbook.eecs.berkeley.edu/overview](http://icbook.eecs.berkeley.edu/overview)):
  - Lecture Slides handed on Teams
  - Weste and Eshraghian, "Principles of VLSI Design – A Systems Perspective
    (2nd ed)", Addison Wesley
  - M. Smith, "Application Specific Integrated Circuits"", Addison-Wesley, 1997
  - J. M. Rabaey, "Digital Integrated Circuits - A Design Perspective",
    Prentice Hall
  - K.C. Chang, “Digital Systems Design with VHDL and Synthesis”, IEEE
    Computer Society

- **Communications**:
  - For Communications there will be handed notes written by the professor
    (in collaboration with Chat-GPT) at the end of each argument section.
  - There is a OneNote shared on the Teams that collects all the slides.
    The slides are also available on Teams.

**Classes:**

- Monday: 11:45-13:15 (Moretti) - 14:30-17:30 (Fanucci)

- Thursday: 14:15-16:15 (Moretti)

- Friday: 15:30-18:30 (Fanucci)

## 📋 Exam

The final grade will be calculated as an average mean of:

- 4 CFU for Communications

- 5 CFU for Electronics. If we choose to do the project, is divided in:
  - 2 CFU for the project
  - 3 CFU for the oral part

Is possible to do split the written and the oral exam in different "appelli".
The important part is to specify which exam we are subscribing to.

### Electronics Exam

It consists in an **oral test** on topics covered in the course.

There is the possibility of a **optional** (_BUT recommended_) Digital Design
project on VHDL and automatic logic synthesis for FPGA technology, which
consists in the _realization of digital electronic system of similar
complexity as seen during class hands-on exercises_. It can be carried by 1-2
people, and must be requested via email.

The source code and testbench will be shared by email delivery along with the
technical report.

The review/Discussion must be carried before the oral exam, in a date taht
will be booked directly with the Professors.

### Communications Exam

Written test to perform. This year there will be a
pre-test before Christmas.

This exam is composed of:

- 5pt in 5 multiple questions

- 20pt in open questions

## 🎯 Course Structure

### Electronics Structure

The course goals are:

- Provide an introduction to the techniques and methodologies used to produce
  embedded systems based on _Very Large Scale Integration_ (VLSI) technology,
  and foundation for further exploration on VLSI

- Circuits and Architectures for basic digital signal processing blocks to be
  used for complex system synthesis according to given performance criteria.

- Provide hands-on experience with software tools used for Computer Aided
  Design (not if doing the project).

The prerequisites are basic understanding of _Electronics Circuits_ and
_Logic design_.

### Communications Structure

The professor shares a OneNote on the Teams,
The communications part is done in 4 different sections:

- Data Transmissions: Analog Communications and Digital Communications

- Wireless Propagation Channel

- Multi-Carrier Modulation

- Diversity and MIMO: foundations of modern wireless systems

At the end of each sections, the professor will hand out possible
questions about that questions.

The questions on the exam will be picked from these handed questions.

### Lab Structure

In labs we will explore VHDL Simulation and Synthesis.

To do the work we need two tools:

- [ModelSim](http://www.mentor.com): for simulations
- [Vivado](http://www.xilinx.com/products/design-tools/vivado/vivado-webpack.html)

For simulation we will use _Questa_ handed by Intel that can
[download the source code from this link](https://www.intel.com/content/www/us/en/software/programmable/quartus-prime/questa-edition.html).

If there are problems with _Questa_ download, another took that can be used is
_Aldec_, that can be [downloaded from this link](https://www.aldec.com/en/products/fpga_simulation/active_hdl_student).

For the synthesis _AMD Vivado_ will be used, [downloadable from this link](http://www.xilinx.com/products/design-tools/vivado/vivado-webpack.html).

During the Lab we will design from scratch a complete digital system, from
requirements to the implementation on a FPGA Board and its test.

We will develop on the **ZYBO** (ZYnq BOard).

## 📖 Suggested Study Order

### Electronics

1. [IC Design Styles and Flows](./electronics/IC%20Design%20Styles%20and%20Flows)
1. [Design Metric and Trade Offs](./electronics/Design%20Metrics%20and%20Trade%20Offs)
1. [CMOS Logic](./electronics/CMOS%20Logic)
1. [Timing Issues](./electronics/Timing%20Issues)
1. [Flip Flop Implementation](./electronics/Flip%20Flop%20Implementation)
1. [Arithmetic](./electronics/Arithmetic)
1. [Design for Low Power](./electronics/Design%20for%20Low%20Power)

**Note**: if you need, [on my GitHub page](https://gabriele-d-cambria.github.io/Appunti-Elettronica-Digitale-2025-2026)
I have posted notes (in Italian) for the Bachelor degree course
"Elettronica Digitale", that shares some arguments.

### Communications

1. [Analog Communications](./communications/Analog%20Communications)
1. [Software Defined Radio](./communications/Software%20Defined%20Radio)
1. [Random Signals](./communications/Random%20Signals)
1. [Digital Communications - PAM](./communications/Digital%20Communications%20-%20PAM)
1. [Digital Communications - QAM](./communications/Digital%20Communications%20-%20QAM)
1. [Wireless Propagation Channel](./communications/Wireless%20Propagation%20Channel)
1. [Multi-Carrier Modulation](./communications/Multi%20Carrier%20Modulation)
1. [Diversity Techniques for Wireless Communications](./communications/Diversity%20Techniques%20for%20Wireless%20Communications)

**Note**: if you need, [on my GitHub page](https://gabriele-d-cambria.github.io/Appunti-Comunicazioni-Numeriche-2025-2026)
I have posted notes (in Italian) for the Bachelor degree course
"Comunicazioni Numeriche", that shares some arguments.

### Lab

1. [Digital Systems](./lab/Digital%20Systems)
1. [Direct Digital Frequency Synthesizer](./lab/Direct%20Digital%20Frequency%20Synthesizer)
1. [Xilinx Vivado](./lab/Xilinx%20Vivado)

## 📜 Disclaimer

These are personal notes, and are to be used for educational purpose only.

The notes are based on Electronics and Communications Systems A.Y.
2026-2027 lessons, taught by Prof. Luca Fanucci, Prof. Marco Moretti, Prof.
Pietro Nannipieri and Prof. Tommaso Bocchi, and on the notes handed by the
professors and available on the official teams and course website.
I do not grant accuracy, completeness or updating.
These are not official notes, and don't replace lessons or official educational
material handed by the professors.

For any doubt, refer to official course material and professors instructions.

If you spot errors, you can report them either by GitHub issue or by contacting
the author directly.

## 📄 License

This work is protected by copyright.
See [LICENSE](./LICENSE) for further details.
