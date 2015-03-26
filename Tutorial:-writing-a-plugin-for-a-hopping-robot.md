### Creating the vars.xml file

    <XML>
      <logging type="string">DEBUG1</logging>
      
      <!-- the name and model description file for the hopper -->
      <robot-model type="string">hopper/hopper.xml</robot-model>

      <!-- elements under this node will be used to initialize the hopper -->
      <init>
        <kinematic type="bool">false</kinematic>

        <!-- initial position (first three elements) and RPY orientation (next
         three elements) for the base -->
        <base>
          <x type="double">0 0 2 0 0 0</x>
        </base>

        <!-- names of all of the joints -->
        <joint>
        <id type="string">ROLL_JOINT PITCH_JOINT PISTON_JOINT</id>

        <!-- numbers of degrees-of-freedom of all of the joints -->
        <dofs type="double">1 1 1</dofs>

        <!-- initial positions of all of the joints -->
        <q type="double">0 0 0</q>

        <!-- the maximum allowable torque for each joint -->
        <max-torque type="double">1e4 1e4 1e4</max-torque>
        </joint>

        <end-effector>
         <id type="string vector">FOOT</id>
        </end-effector>
      </init>
     
      <plugin>
        <id type="string">joint-PID-controller        hopper-controller</id>
        <file type="string">libjoint-PID-controller.so  libhopper-controller.so</file>
        <active type="bool">true              true</active>
      </plugin>
      
      <joint-PID-controller>
        <priority type="double">4</priority>
        <real-time-factor type="double">1</real-time-factor>
        <!-- Gains are for the q of joint ids respectively -->
        <gains>
          <kp type="double">2e1 2e1 2e1</kp>
          <kv type="double">1e-1 1e-1 1e-1</kv>
          <ki type="double">3e-3 3e-3 3e-3</ki>
        </gains>
      </joint-PID-controller>

    </XML>