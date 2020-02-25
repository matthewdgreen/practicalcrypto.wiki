_Dates are subject to radical & arbitrary change. Reading assignments are due prior to beginning of the *subsequent* class._

# Textbooks and Resources: 

* Jonathan Katz, Yehuda Lindell: [**Modern Cryptography**](https://www.crcpress.com/Introduction-to-Modern-Cryptography-Principles-and-Protocols/Katz-Lindell/p/book/9781584885511)
* Ross Anderson: [**Security Engineering**](http://www.cl.cam.ac.uk/~rja14/book.html) (PDFs available online)
* _Optional Reference:_ Alfred J. Menezes, Paul C. van Oorschot and Scott A. Vanstone: [Handbook of Applied Cryptography](http://cacr.uwaterloo.ca/hac/) (PDFs available online)

* Class Piazza: https://piazza.com/class/jjztfe90qacw3
* Turn in assignments via Blackboard

# Grading criteria

* Written homework assignments (10% of grade, see grading notes below)
* Programming assignments (40% of grade)
* Two exams (40% of grade, combined)
* Class participation (10% of grade)

Written assignments will be graded probabilistically. This means that not all homework questions will be graded, but specific (student, problem number) pairs will be selected using a cryptographically-secure pseudorandom number generator. Your overall homework grade will be based on the grades for these questions, and *only* these questions.

There is no scheduled final exam for this course. Examinations will include two *in class* midterm exams. However: at the instructor's sole discretion one of the in-class midterm exams may be substituted for a final exam (during the scheduled exam period). This will be announced during the second half of the semester. Thus, students are expected to maintain availability to take the final exam during the scheduled finals period, unless the instructor excuses them.

Except where explicitly noted, all assignments are to be completed *individually* by students. You are bound by the CS [academic integrity code](https://www.cs.jhu.edu/academic-integrity-code/).
 
# Course Schedule

### 1/27: Introduction  
* Weekly written assignment 1 [handed out](https://github.com/matthewdgreen/practicalcrypto/blob/master/Assignments/weekly1.pdf), due Monday 2/3 11:59pm
* Reading: Anderson (Security Engineering), Chapter entitled [Cryptography](http://www.cl.cam.ac.uk/~rja14/Papers/SEv2-c05.pdf): Sections on Symmetric Crypto Primitives (5.4 in online version)

### 1/29: Intro to Cryptographic Primitives I (Symmetric key crypto)
* Reading (supplementary, optional): Handbook of Applied Cryptography, chapter entitled "[Block Ciphers](http://cacr.uwaterloo.ca/hac/about/chap7.pdf)". 
* Programming assignment 1 [is out](https://github.com/matthewdgreen/practicalcrypto/blob/master/Assignments/Assignment1/hw1.pdf)

### 2/3: Intro to Cryptographic Primitives II (Symmetric key crypto continued)
* Reading: Anderson (Security Engineering), Chapter entitled [Cryptography](http://www.cl.cam.ac.uk/~rja14/Papers/SEv2-c05.pdf):
Asymmetric Crypto Primitives (5.7 in online version).
* Reading (supplementary, optional): Handbook of Applied Cryptography, chapter entitled "[Public Key Encryption](http://cacr.uwaterloo.ca/hac/about/chap8.pdf)". 
* [Weekly Assignment #2](https://github.com/matthewdgreen/practicalcrypto/blob/master/Assignments/weekly2.pdf) is out, due in one week
 
### 2/5: Intro to Cryptographic Primitives III (Symmetric crypto)
* Programming Assignment 1 is due on Weds 2/12, 11:59pm!
* Reading: [Lucky13](http://www.isg.rhul.ac.uk/tls/TLStiming.pdf)

### 2/10: Intro to Cryptographic Primitives IV (Public-key crypto)
* Reading: [Twenty Years of Attacks on RSA](https://crypto.stanford.edu/~dabo/papers/RSA-survey.pdf)

### 2/12: Crypto Primitives V (Public-key crypto cont'd)
* Reading: [Imperfect Forward Secrecy](https://weakdh.org/imperfect-forward-secrecy-ccs15.pdf)

### 2/17: Crypto Primitives VI
* Reading: [Mining your Ps and Qs](https://factorable.net/weakkeys12.extended.pdf)
* [Weekly Assignment #3 is out](https://github.com/matthewdgreen/practicalcrypto/blob/master/Assignments/weekly3.pdf)

### 2/19: Protocols I: TLS
* Reading: Borisov, Goldberg, Brewer [Off-the-Record Communication](https://otr.cypherpunks.ca/otr-wpes.pdf)

### 2/24: Protocols II: TLS, Signal
* [Wagner, Schneier: Analysis of SSL 3.0](https://www.schneier.com/academic/paperfiles/paper-ssl-revised.pdf)
* [Assignment 2 is out](https://github.com/matthewdgreen/practicalcrypto/blob/master/Assignments/Assignment2/hw2.pdf)

### 2/26: Physical Security 
* Reading: [Anderson, Physical Tamper Resistance](http://www.cl.cam.ac.uk/~rja14/Papers/SEv2-c16.pdf)

### 3/2:  Side Channel Attacks I
* Reading: [Kocher, Timing attack on RSA & DL systems](http://web.cse.msstate.edu/~ramkumar/TimingAttacks.pdf)
* Reading: [Bernstein, Cache timing attacks on AES](https://cr.yp.to/antiforgery/cachetiming-20050414.pdf)
* Optional (http://courses.csail.mit.edu/6.857/2006/handouts/TimingAttacks.pdf)
* Assignment 2 due today, 11:59pm

### 3/4:  Side Channel Attacks I
* Bernstein: [Cache timing attacks on AES](https://cr.yp.to/antiforgery/cachetiming-20050414.pdf)

### 3/9: Side Channel Attacks II/Physical Security I
* Reading: Bardou _et al._, [Efficient Padding Oracle Attacks on Cryptographic
Hardware](https://hal.inria.fr/hal-00691958v2/document)
* Reading (optional): Remote Timing Attacks are Practical](https://crypto.stanford.edu/~dabo/papers/ssl-timing.pdf)
* Assignment 2 due

### 3/11: MIDTERM EXAM (IN CLASS)

### 3/16: SPRING BREAK
### 3/18: SPRING BREAK

### 3/23: Side channels II:
* Reading: [Spectre Paper](https://spectreattack.com/spectre.pdf)
* Optional: [Foreshadow](https://foreshadowattack.eu/foreshadow.pdf)
* Assignment 3 handed out

### 3/25: Provable Security I
* [Rogaway: Provable Security](http://web.cs.ucdavis.edu/~rogaway/papers/cc.pdf)
* [On the Provable Security of TLS, Part 1](https://blog.cryptographyengineering.com/2012/09/06/on-provable-security-of-tls-part-1/)

### 3/30: Provable Security II
* [Koblitz, Menezes: Another Look at Provable Security](https://eprint.iacr.org/2004/152.pdf)
* Optional Reading: Checkoway et al. [A systematic analysis of the Juniper Dual EC incident](https://eprint.iacr.org/2016/376.pdf)

### 4/1: Provable Security (contd)
* [Satoshi's Bitcoin Paper](https://bitcoin.org/bitcoin.pdf)
* [Ethereum Yellow Paper](http://gavwood.com/paper.pdf)

### 4/6: Provable Security (contd)
* Assignment 3 due today, 11:59pm

### 4/8: Bitcoin 
* Biondi, Desclaux: [Silver Needle in the Skype](https://www.blackhat.com/presentations/bh-europe-06/bh-eu-06-biondi/bh-eu-06-biondi-up.pdf) (2006, REing of Skype binary)

### 4/13:
* [Lawson: Designing and Attacking DRM](http://www.slideshare.net/rootlabs/designing-and-attacking-drm-rsa-2008)

### 4/15: TBD (to accommodate schedule overflow)

### 4/20: (No class)
* Reading: [Bellare, Practice-Oriented Provable Security](http://cseweb.ucsd.edu/~mihir/papers/pops.pdf)

### 4/22: DRM
* Reading: [Kohno: Breaking and Repairing SSH](http://homes.cs.washington.edu/~yoshi/papers/SSH/)

### 4/27: Zero Knowledge

### 4/29: TBD (to accommodate schedule overflow)
