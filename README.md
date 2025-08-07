# Basic VLAN Configuration Home Lab <br>
<img width="814" height="368" alt="image" src="https://github.com/user-attachments/assets/2e843a2c-9ac7-4104-8ff1-c4c2fe7e21bf" /> <br>

# Technology Utilized
- CISCO Packet Tracer
- Switches
- VLAN 

## Objectives: 
To set up an office network with four VLANs: one for regular office staff, one for HR,
one for IT and one for VoIP (Voice over IP) devices like IP phones. A core switch will
connect two access switches, and you will test connectivity between them.

### Activity 1: Set up the environment by adding Devices to the Workspace
- From the End Devices section and the Network Devices section, drag and drop:
  - 5 PCs (PC-0, PC-1, PC-2, PC-3, PC-5), 2 IP Phones (IP Phone 0, IP Phone 1)
  - 3 Switches (Switch-0, Switch-1, Switch-2) <br>
<img width="711" height="474" alt="image" src="https://github.com/user-attachments/assets/9e568bbf-d4b2-4e34-8a58-71eec13291e3" /><br>

- #### Physically Connect Devices:
  - Connect the following devices using the copper straight-through cable:
    - PC-0 to Switch-0 (FastEthernet 0/1)
    - IP Phone 0 to Switch 0 (Switch to FastEthernet 0/2)
    - PC-1 to IP Phone 0. (PC to FastEthernet 0/3)
    - IP Phone 1 to Switch 0 (Switch to FastEthernet 0/4)
    - PC-2 to IP Phone 1. (PC to FastEthernet 0/5)
    - PC-3 to Switch-1 (FastEthernet 0/6)
    - PC-2 to Switch-1 (FastEthernet 0/7)
  - Connect the following devices using the copper straight-through cable:
    - Connect the Access Switches to the Core Switch.
      - Switch-0 to Switch-2 (GigabitEthernet 0/1 to GigabitEthernet 0/1).
      - Switch-1 to Switch-2 (GigabitEthernet 0/1 to GigabitEthernet 0/2).
  - Make a legend plan for the VLAN and IP configuration: <br>
<img width="838" height="399" alt="image" src="https://github.com/user-attachments/assets/d69198e2-6b3d-4c52-a999-e6c6e562547e" /><br>


### Activity 2: Configure the Core Switch
- Create VLANs for the following: 10 - Office, 20 - HR, 30 - IT , 40 - Voice<br>
<img width="838" height="379" alt="image" src="https://github.com/user-attachments/assets/691027ac-d2cb-4dfd-ba50-a85ea3079ce8" />
<img width="842" height="434" alt="image" src="https://github.com/user-attachments/assets/bf53af94-bd88-47dc-8c96-3cb9b3a1d454" /><br>
- Configure Trunk ports on Core Switch<br>
<img width="840" height="391" alt="image" src="https://github.com/user-attachments/assets/13791213-fb48-488a-80f8-ee8c102d052f" /><br>

### Activity 3: Configure VLANs on Access Switch 0 (AccessSwitch1)
- Create VLANs for the following: 10 - Office, 20 - HR , 40 - Voice<br>
<img width="700" height="520" alt="image" src="https://github.com/user-attachments/assets/fe7356b0-9511-43f0-aa8b-58014315a32a" /><br>
- Configure the uplink to the core switch as a trunk:<br>
<img width="632" height="98" alt="image" src="https://github.com/user-attachments/assets/72e6a74f-e658-4a84-b8d1-509a63be461b" /><br>
- Assign access and voice ports to VLAN 10 for office computers and VLAN 20 for HR computers:<br>
<img width="657" height="381" alt="image" src="https://github.com/user-attachments/assets/2a86f9bc-02df-4cfc-9fa0-f5a9b9bc595d" /><br>

### Activity 4: Configure VLANs on Access Switch 1 (AccessSwitch2)
- Create VLANs for the following: 30 - IT<br>
<img width="841" height="448" alt="image" src="https://github.com/user-attachments/assets/84714c61-10cf-4174-b2dc-a22a7ae9dcdb" /><br>
- Configure the uplink to the core switch as a trunk:<br>
<img width="560" height="54" alt="image" src="https://github.com/user-attachments/assets/b206b2a8-fbb2-4eb7-9ffa-e6b3c95d0a26" /><br>
- Assign access and voice ports to VLAN 30 for IT computers:<br>
<img width="442" height="86" alt="image" src="https://github.com/user-attachments/assets/c72755f2-3cc2-4678-8d4e-405fb978d6d3" /><br>

### Activity 5: Test the VLAN Configuration (Test the connectivity by pinging the PCs in the same VLAN)<br>
<img width="1062" height="337" alt="image" src="https://github.com/user-attachments/assets/3abcf5d4-3e00-4d65-b807-5a3a6d4d8f57" />
<img width="1096" height="404" alt="image" src="https://github.com/user-attachments/assets/f09c9cfb-b6b0-48af-9dc5-165126293bbb" /><br>
- Ping the PCs on different VLANs. They should fail the pings.<br>
<img width="1101" height="367" alt="image" src="https://github.com/user-attachments/assets/716a8c1f-b5d1-4b47-9cd6-f09415ce2347" /><br>

### Study Notes
- Core Vs Access Switches<br>
<img width="639" height="409" alt="image" src="https://github.com/user-attachments/assets/10e0720f-056e-4251-ab4e-fa9d717e72ce" /><br>
- Data VLAN vs Voice VLAN<br>
<img width="711" height="229" alt="image" src="https://github.com/user-attachments/assets/95195289-f275-49cd-b864-57251dd5ba63" /><br>


