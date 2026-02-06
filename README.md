# Multi-Robot Setup with Multimaster

Multi-robot launch files using FKIE multimaster for ROS.

> [!IMPORTANT]  
> Deploy this setup on **EVERY** robot in the team with matching IP addresses.

> [!CAUTION]
> Package names are DIFFERENT between ROS Melodic and Noetic. Use the correct launch files for your version.

## Files

**For Robots:**
- `multi_robo_melodic.launch` / `multi_robo_noetic.launch` - Robot launch files
- `multimaster_config.yaml` - Topic sync configuration
- `robot_hosts.yaml` - IP addresses

**For Laptop:**
- `laptop_multimaster_melodic.launch` / `laptop_multimaster_noetic.launch` - Laptop launch files
- `laptop_sync_config.yaml` - Laptop topic sync configuration

---

## Quick Start

### 1. Installation

#### ROS Noetic:
```bash
sudo apt-get update
sudo apt-get install ros-noetic-fkie-multimaster-suite
```

#### ROS Melodic/Kinetic:
```bash
sudo apt-get install ros-melodic-fkie-multimaster
```

### 2. Network Configuration

On **each machine**, add to `~/.bashrc`:
```bash
export ROS_MASTER_URI=http://localhost:11311
export ROS_IP=<THIS_MACHINE_IP>  # e.g., 100.100.248.6
```

Then: `source ~/.bashrc`

### 3. Update IP Addresses

Edit `robot_hosts.yaml` on all machines with IPs of ALL robots and laptops:
```yaml
robot_hosts:
  - '100.100.248.6'   # robot 1
  - '100.115.172.89'  # robot 2
  - '100.115.67.26'   # laptop
```

Update the `robot_hosts` argument in laptop launch files with same IPs.

### 4. Launch

**On each robot:**
```bash
# Melodic
roslaunch ~/multi_robot/multi_robo_melodic.launch robot_name:=rosbot_1

# Noetic
roslaunch ~/multi_robot/multi_robo_noetic.launch robot_name:=rosbot_1
```

**On laptop:**
```bash
# Melodic
roslaunch ~/multi_robot/laptop_multimaster_melodic.launch

# Noetic
roslaunch ~/multi_robot/laptop_multimaster_noetic.launch
```

---

## ROS Version Differences

> [!CAUTION]
> ROS package names in launch files are DIFFERENT between versions!

| Component | Melodic/Kinetic | Noetic |
|-----------|-----------------|--------|
| **APT Package** | `ros-melodic-fkie-multimaster` | `ros-noetic-fkie-multimaster-suite` |
| **Launch file** | `*_melodic.launch` | `*_noetic.launch` |
| **Discovery pkg** | `master_discovery_fkie` | `fkie_master_discovery` |
| **Sync pkg** | `master_sync_fkie` | `fkie_master_sync` |

---

## Configuration

### Topic Sync

Edit `multimaster_config.yaml` (robots) or `laptop_sync_config.yaml` (laptop):

```yaml
sync_topics:
  - /rosbot_1/.*   # Regex patterns
  - /tf
  - /tf_static

ignore_topics:
  - /rosout.*
  - /diagnostics.*
```

> [!TIP]
> Use compressed image topics (`/camera/image_raw/compressed`) to save bandwidth.

---

## Troubleshooting

### Verify robots can see each other:
```bash
# Melodic/Kinetic
rosrun master_discovery_fkie zeroconf_cli list

# Noetic
rosrun fkie_master_discovery zeroconf_cli list
```

### Check topics are syncing:
```bash
rostopic list  # Should see topics from all robots
```

### Common Issues

**Robots not discovering:**
- Verify IPs in `robot_hosts.yaml` match actual IPs
- Check firewall: `sudo ufw status`
- Ensure `ROS_IP` is set correctly: `echo $ROS_IP`
- Test connectivity: `ping <robot_ip>`

**Topics not syncing:**
- Check topic names match: `rostopic list`
- Verify patterns in config files use correct regex
- Check logs: `rosnode info master_sync`

**Wrong launch file:**
```bash
# Verify packages exist (Melodic/Kinetic)
rospack find master_discovery_fkie

# Verify packages exist (Noetic)
rospack find fkie_master_discovery
```

> [!IMPORTANT]  
> All machines must have synchronized time. Install NTP: `sudo apt-get install ntp`

---

## Alternative: Single Master (Simpler)

> [!WARNING]  
> Single master has **single point of failure**. Use multimaster for production.

### Setup

**On master laptop:**
```bash
export ROS_MASTER_URI=http://LAPTOP_IP:11311
export ROS_IP=LAPTOP_IP
roscore
```

**On each robot:**
```bash
export ROS_MASTER_URI=http://LAPTOP_IP:11311  # Same as laptop
export ROS_IP=ROBOT_IP  # This robot's IP
roslaunch ~/multi_robot/multi_robo_melodic.launch robot_name:=rosbot_1 enable_multimaster:=false
```

### Single Master vs Multimaster

| Feature | Single Master | Multimaster |
|---------|---------------|-------------|
| Setup | ⭐ Easy | ⭐⭐⭐ Complex |
| Fault Tolerance | ❌ No | ✅ Yes |
| Autonomy | ❌ No | ✅ Yes |
| Bandwidth | ❌ High | ✅ Optimized |
| Recovery | ❌ Manual | ✅ Auto |

**Use single master for:** Quick tests, lab demos, 2-3 robots
**Use multimaster for:** Production, field robotics, large fleets

---

## Quick Reference

### Verification Commands
```bash
echo $ROS_IP
echo $ROS_MASTER_URI
rostopic list
rosnode list | grep master
ping <other_robot_ip>
```

### Installation by Version
```bash
# Noetic
sudo apt-get install ros-noetic-fkie-multimaster-suite

# Melodic/Kinetic
sudo apt-get install ros-melodic-fkie-multimaster
```
