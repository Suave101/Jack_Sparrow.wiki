# Exordium
To first understand the question of how many CAN busses could fit on an FRC robot, we need to know why we are asking this question. This information could be helpful if you were creating a dynamic code interface that locates each CAN device on an FRC Robot and attempts to map each motor to a controller input autonomously.
# Understanding the Physical and Digital Limitations
According to the [notes on CAN systems by the University of Michigan](https://www.eecs.umich.edu/courses/eecs461/doc/CAN_notes.pdf), "In general, bus utilization should not exceed 30% of the bus capacity". This means that you could have 100% of the devices the system could handle but, it would slow down the system therein limiting the response time that could possibly cause you to lose control of your robot. This would be a constraint due to the FRC Manual stating in [rule 7.1 G101 Part A](https://firstfrc.blob.core.windows.net/frc2022/Manual/Sections/2022FRCGameManual-07.pdf) "uncontrolled motion that cannot be stopped by the DRIVE TEAM", is a violation with the consequence of disqualification for a match if you lose control before a match or your robot could be disabled during a match by the FMS if you lose control during the match. Therefore, there is no good static number to find the maximum amount [data packet with a static frame size](https://docs.wpilib.org/en/stable/docs/software/can-devices/can-addressing.html#device-number). According to the [FRC CAN System's Specifications](https://docs.wpilib.org/en/stable/docs/software/can-devices/can-addressing.html#frc-can-device-specifications), the [device number is a 6-bit value](https://docs.wpilib.org/en/stable/docs/software/can-devices/can-addressing.html#device-number), limiting the device ID's to 64 but, the ID 0 is reserved therefor we get a final answer of 63 possible CAN Addresses. This may be the maximum you could possibly use but, please take into account the implications of your actions when not taking into account the recommended 30% bus capacity.
# Finding the Maximum for Your Robot
You must access the CAN Status object within the WPILIB library. Here are the links for some languages:
* [Python](https://robotpy.readthedocs.io/projects/wpilib/en/stable/wpilib/CANStatus.html)
* [Java](https://first.wpi.edu/wpilib/allwpilib/docs/release/java/edu/wpi/first/hal/can/CANStatus.html)
* [C++](https://first.wpi.edu/wpilib/allwpilib/docs/release/cpp/structfrc_1_1_c_a_n_status.html)
Please note that the code is generally the same in each language except for the syntax of the language itself. For Python, this is because it's just a port of the other language's libraries. To get back on topic, you will need to get the "percentBusUtilization" property of the CAN Status object. Here are some snippets of code for Python and Java language:
<br>
<details open>
<summary>Python</summary>
<br>
WPILIB Documentation found <a href="https://robotpy.readthedocs.io/projects/wpilib/en/stable/wpilib.html">here</a>
<pre>
class MyRobot(<a href="https://robotpy.readthedocs.io/projects/wpilib/en/stable/wpilib/TimedRobot.html">wpilib.TimedRobot</a>):
    def robotInit(self):
        PORBU = <a href="https://robotpy.readthedocs.io/projects/wpilib/en/stable/wpilib/CANStatus.html#wpilib.CANStatus.percentBusUtilization">wpilib.CANStatus.percentBusUtilization</a> / 30  # Percent of Recommended Bus Utilization
</pre>
</details>
<br>
<details>
<summary>Java</summary>
<br>
<pre>
public class Robot extends TimedRobot {
  private static final Double PORBU = edu.wpi.first.hal.can.CANStatus.percentBusUtilization / 30;
}
</pre>
</details><br>
With this code, you can determine if your robot has too many CAN devices. The way that WPILIB gets this percentage is <a href="https://www.eecs.umich.edu/courses/eecs461/doc/CAN_notes.pdf">here</a> in section 1.3 of the scholarly paper. You could write an IF statement called periodically in a custom periodic function that sends this percentage to a Network Table that changes colors depending on the percentage being above or below 30%.
<h2>Some Links for Good Measure</h2>
https://www.eecs.umich.edu/courses/eecs461/doc/CAN_notes.pdf
https://www.ni.com/en-us/innovations/white-papers/06/controller-area-network--can--overview.html#section--206487379
<meta name="google-site-verification" content="PeFAhT0RzmRtJGNA50KMH4u06mtAOdRNGb2lhYOtInc" />