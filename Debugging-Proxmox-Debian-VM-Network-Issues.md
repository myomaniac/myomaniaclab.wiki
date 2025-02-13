<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Debugging Proxmox Debian VM Network Issues</h1>
<h2>Overview</h2>
<p>This document provides a step-by-step log of the issues encountered while setting up networking for a Debian VM on Proxmox, why they happened, and how they were resolved.</p>
<hr>
<h2><strong>Issue 1: Debian VM Had No Network Interface</strong></h2>
<h3><strong>Symptoms:</strong></h3>
<ul>
<li>Running <code inline="">ip link show</code> inside the VM only displayed <code inline="">lo</code> (loopback), with no <code inline="">eth0</code> or <code inline="">ensX</code>.</li>
<li>The VM was unable to reach the Proxmox host or external networks.</li>
</ul>
<h3><strong>Cause:</strong></h3>
<ul>
<li>The Virtio network adapter was present in Proxmox but was not being detected by Debian.</li>
<li>The necessary driver (<code inline="">virtio_net</code>) was not initializing the network interface correctly.</li>
</ul>
<h3><strong>Solution:</strong></h3>
<ol>
<li>
<p><strong>Verify that the Virtio network device was present</strong>:</p>
<pre><code class="language-bash">lspci | grep -i ethernet
</code></pre>
<p>Output confirmed that the Virtio network adapter was present (<code inline="">Red Hat, Inc. Virtio network device</code>).</p>
</li>
<li>
<p><strong>Manually load the Virtio network module</strong>:</p>
<pre><code class="language-bash">sudo modprobe virtio_net
</code></pre>
<p>However, this did not make the interface appear.</p>
</li>
<li>
<p><strong>Force a PCI bus rescan</strong>:</p>
<pre><code class="language-bash">echo 1 &gt; /sys/bus/pci/rescan
</code></pre>
<p>This also did not help, confirming the issue was deeper.</p>
</li>
</ol>
<hr>
<h2><strong>Issue 2: Proxmox VM Was Not Properly Attached to <code inline="">vmbr0</code></strong></h2>
<h3><strong>Symptoms:</strong></h3>
<ul>
<li>Running <code inline="">brctl show vmbr0</code> on Proxmox did not list the VM's interface.</li>
</ul>
<h3><strong>Cause:</strong></h3>
<ul>
<li>The VM's network interface (<code inline="">net0</code>) was assigned to <code inline="">vmbr0</code> in Proxmox but was not properly attached.</li>
</ul>
<h3><strong>Solution:</strong></h3>
<ol>
<li>
<p><strong>Remove and re-add the network interface in Proxmox</strong>:</p>
<pre><code class="language-bash">qm set 102 -delete net0
qm set 102 -net0 virtio,bridge=vmbr0
</code></pre>
</li>
<li>
<p><strong>Restart the VM</strong>:</p>
<pre><code class="language-bash">qm stop 102
qm start 102
</code></pre>
</li>
<li>
<p><strong>Confirm the VM’s network interface appeared inside Debian</strong>:</p>
<pre><code class="language-bash">ip link show
</code></pre>
<p>✅ <strong>Success!</strong> The interface (<code inline="">ens18</code>) appeared.</p>
</li>
</ol>
<hr>
<h2><strong>Issue 3: No IP Assigned to Network Interface</strong></h2>
<h3><strong>Symptoms:</strong></h3>
<ul>
<li><code inline="">ens18</code> was now detected, but it had no IP address.</li>
<li>The VM could not communicate with the Proxmox host or the internet.</li>
</ul>
<h3><strong>Cause:</strong></h3>
<ul>
<li>DHCP did not automatically assign an IP to the interface.</li>
</ul>
<h3><strong>Solution:</strong></h3>
<ol>
<li>
<p><strong>Manually request an IP via DHCP</strong>:</p>
<pre><code class="language-bash">sudo dhclient ens18
</code></pre>
<p>✅ <strong>Success!</strong> The VM was assigned an IP (<code inline="">10.0.0.95</code>).</p>
</li>
<li>
<p><strong>To make the configuration persistent, we updated <code inline="">/etc/network/interfaces</code></strong>:</p>
<pre><code class="language-bash">nano /etc/network/interfaces
</code></pre>
<p>Added:</p>
<pre><code>auto ens18
iface ens18 inet dhcp
</code></pre>
</li>
<li>
<p><strong>Restart networking service</strong>:</p>
<pre><code class="language-bash">systemctl restart networking
</code></pre>
</li>
</ol>
<hr>
<h2><strong>Final Fixes for Persistence</strong></h2>
<p>To ensure the network remains functional after reboot:</p>
<ol>
<li>
<p><strong>Ensure the Virtio network module loads at boot</strong>:</p>
<pre><code class="language-bash">echo "virtio_net" &gt;&gt; /etc/modules
</code></pre>
</li>
<li>
<p><strong>(Optional) Set a Static IP</strong>:</p>
<pre><code class="language-bash">nano /etc/network/interfaces
</code></pre>
<p>Add:</p>
<pre><code>auto ens18
iface ens18 inet static
    address 10.0.0.162
    netmask 255.255.255.0
    gateway 10.0.0.1
    dns-nameservers 8.8.8.8 8.8.4.4
</code></pre>
<p>Then apply changes:</p>
<pre><code class="language-bash">systemctl restart networking
</code></pre>
</li>
</ol>
<hr>
<h2><strong>Summary of Problems &amp; Fixes</strong></h2>

Issue | Cause | Solution
-- | -- | --
Debian VM had no network | Virtio network adapter not initializing | Loaded virtio_net module, forced PCI rescan
VM not attached to vmbr0 | Proxmox misconfiguration | Removed and re-added net0 in Proxmox
No IP assigned | DHCP did not request an IP | Manually ran dhclient ens18


<p>✅ <strong>Final Status:</strong> VM networking is fully functional and persistent after reboot! 🚀</p></body></html><!--EndFragment-->
</body>
</html>