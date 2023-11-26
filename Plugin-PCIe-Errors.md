<table>
<thead>
<tr class="header">
<th><p><strong>Name:</strong></p></th>
<th><p>PCIe_Errors plugin</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Type:</strong></p></td>
<td><p>read</p></td>
</tr>
<tr class="even">
<td><p><strong>Callbacks:</strong></p></td>
<td><p>init, config, read, shutdown</p></td>
</tr>
<tr class="odd">
<td><p><strong>Status:</strong></p></td>
<td><p>supported</p></td>
</tr>
<tr class="even">
<td><p><strong>FirstVersion:</strong></p></td>
<td><p><a href="Version-5.10" title="wikilink">5.10</a></p></td>
</tr>
<tr class="odd">
<td><p><strong>Copyright:</strong></p></td>
<td><p><em>2019</em> Intel Corporation</p></td>
</tr>
<tr class="even">
<td><p><strong>License:</strong></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Manpage:</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>See also:</p></td>
<td><p><a href="Table-of-Plugins" title="wikilink">List of Plugins</a></p></td>
</tr>
</tbody>
</table>

The purpose of this feature is to monitor and report PCI Express errors. There are two mechanisms for error handling. First is base line which is mandatory for every PCIe device, but provides only limited information as there are only four error types. It resides in Device Status register of PCI Express capability. The second is extended capability with Advance Error Reporting. It can provide detailed information about errors set on device. Its occurrence is optional, and not every device provides this extended information.

## Synopsis

[see PCIe Errors High Level Design](https://wiki.opnfv.org/display/fastpath/PCIe+Errors+High+Level+Design)

```
 <Plugin pcie_errors>
        Source "sysfs"
        AccessDir "/sys/bus/pci"
        ReportMasked false
        PersistentNotifications false
        FirstFullRead false
        LogFile "/var/log/syslog"
        <MsgPattern "AER">
                <Match>
                        Name "aer error"
                        Regex "AER:.*error received"
                        SubmatchIdx -1
                </Match>
                <Match>
                        Name "incident time"
                        Regex "(... .. ..:..:..) .* pcieport.*AER"
                        IsMandatory false
                </Match>
                <Match>
                        Name "root port"
                        Regex "pcieport (.*): AER:"
                </Match>
                <Match>
                        Name "device"
                        Regex " ([0-9a-fA-F:\\.]*): PCIe Bus Error"
                </Match>
                <Match>
                        Name "severity"
                        Regex "severity=([^,]*)"
                </Match>
                <Match>
                        Name "error type"
                        Regex "type=(.*),"
                        IsMandatory false
                </Match>
                <Match>
                        Name "id"
                        Regex ", id=(.*)"
                </Match>
        </MsgPattern>
 </Plugin>
```

### Parameters

needs to be added

## Metrics

<table>
<thead>
<tr class="header">
<th><p><br />
Metric/Feature/Input</p></th>
<th><p><br />
Name</p></th>
<th><p><br />
Date Type</p></th>
<th><p><br />
Format Example</p></th>
<th><p><br />
Description</p></th>
<th><p><br />
Dependencies</p></th>
<th><p><br />
Limitations</p></th>
<th><p><br />
Comments</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><br />
</p></td>
<td><p><br />
PCIe AER Plugin</p></td>
<td><p><br />
-</p></td>
<td><p><br />
-</p></td>
<td><p><br />
Plugin to provide PCIe AER metrics, errors, notifications &amp; device information</p></td>
<td><p><br />
Depends on sysfs and proc file systems</p></td>
<td><p><br />
To be used on little endian systems.</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Feature</p></td>
<td><p><br />
Device Domain</p></td>
<td><p><br />
Hex</p></td>
<td><p><br />
10</p></td>
<td><p><br />
The PCI address domain consisting of three distinct address spaces: configuration, memory, and I/O space.</p></td>
<td><p><br />
None</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Feature</p></td>
<td><p><br />
Device Bus</p></td>
<td><p><br />
Hex</p></td>
<td><p><br />
10</p></td>
<td><p><br />
PCIe Bus number</p></td>
<td><p><br />
None</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Feature</p></td>
<td><p><br />
Device ID</p></td>
<td><p><br />
Hex</p></td>
<td><p><br />
3597</p></td>
<td><p><br />
PCIe Device ID of the device</p></td>
<td><p><br />
None</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Feature</p></td>
<td><p><br />
Device Function</p></td>
<td><p><br />
Hex</p></td>
<td><p><br />
10</p></td>
<td><p><br />
Bus:Device.Function notation used to succinctly describe PCI and PCIe devices</p></td>
<td><p><br />
None</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Feature</p></td>
<td><p><br />
Instance Type</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
correctable/uncorrectable</p></td>
<td><p><br />
PCIe instance type</p></td>
<td><p><br />
None</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Feature</p></td>
<td><p><br />
Severity</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Fatal/Non-fatal</p></td>
<td><p><br />
Severity flag indicating nature of severity of uncorrectable errors with fatal or non-fatal error types</p></td>
<td><p><br />
None</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Feature</p></td>
<td><p><br />
Persistent Notification</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
True/False</p></td>
<td><p><br />
If any uncorrectible error is already reported once, persistent flag is set in the plugin and not reported again</p></td>
<td><p><br />
None</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Uncorrectable Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
uncorrectable</p></td>
<td><p><br />
The errors which don’t have impact on integrity of the PCI Express fabric, but data/information is lost. Non-fatal errors are corrupted transactions that can’t be corrected by PCIe hardware.<br />
<br />
However, the PCI Express fabric continues to function correctly and other transactions are unaffected, only particular transaction is affected. Recovery from a non-fatal error may or may not, depends on device-specific software associated with the requester that initiated the transaction</p></td>
<td><p><br />
None</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Correctable Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
correctable</p></td>
<td><p><br />
the errors which may have an impact on performance (like latency, bandwidth), but no data/information is lost and PCIe fabric remains reliable. Such errors are corrected by hardware and no software intervention is required</p></td>
<td><p><br />
None</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Severity Non-Fatal Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
non_fatal</p></td>
<td><p><br />
Error severity indicating no reboot necessary</p></td>
<td><p><br />
None</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Severity Fatal Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
fatal</p></td>
<td><p><br />
Error severity indicating reboot necessary</p></td>
<td><p><br />
None</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Unsupported Request</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
unsupported</p></td>
<td><p><br />
This error occurs when an endpoint or a root port recieves any of a set of transactions as defined by PCIe Spec defined in [1]. In all cases the TLP is deleted in the Hard IP block and not presented to the Application Layer. If the TLP is a non-posted request, the Hard IP block generates a completion with Unsupported Request status.</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Data Link Protocol Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Data Link Protocol</p></td>
<td><p><br />
This error occurs when a sequence number specified by the Ack/Nak block in the Data Link Layer (AckNak_Seq_Num) does not correspond to an unacknowledged TLP.</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Surprise Down Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Surprise Down</p></td>
<td><p><br />
When the PCIe device goes down without a notice</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Poisoned TLP Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Poisoned TLP</p></td>
<td><p><br />
anytime a poisoned TLP is destined to PCIe device, IIO module will drop the poisoned data packet, contain the error in the domain that it was detected in, bring down the link, and signal a fatal error to SW/FW</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Flow Control Protocol Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Flow Control Protocol</p></td>
<td><p><br />
An uncorrected error in flow control protocol found in transaction layer that prevents flow control credits transactions being sent. This error occurs when a component does not receive update flow control credits with the 200 µs limit.</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Completion Timeout Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Completion Timeout</p></td>
<td><p><br />
This error occurs when a request originating from the Application Layer does not generate a corresponding completion TLP within the established time. It is the responsibility of the Application Layer logic to provide the completion timeout mechanism. The completion timeout should be reported from the Transaction Layer using the cpl_err[0] signal.</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Completer Abort Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Completer Abort</p></td>
<td><p><br />
The Application Layer reports this error using thecpl_err[2]signal when it aborts receipt of a TLP.</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Unexpected Completion Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Unexpected Completion</p></td>
<td><p><br />
This error is caused by an unexpected completion transaction as listed in [1]. The TLP is not presented to the Application Layer; the Hard IP block deletes it.</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Receiver Overflow Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Receiver Overflow</p></td>
<td><p><br />
This error occurs when a component receives a TLP that violates the FC credits allocated for this type of TLP. In all cases the hard IP block deletes the TLP and it is not presented to the Application Layer.</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Malformed TLP Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Malformed TLP</p></td>
<td><p><br />
This error is caused by an unexpected completion transaction as listed in [1]. The TLP is not presented to the Application Layer; the Hard IP block deletes it.</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
ECRC Uncorrected Error Status</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
ECRC</p></td>
<td><p><br />
ECRC ensures end-to-end data integrity for systems that require high reliability. When the ECRC generation option is turned on, errors are detected when receiving TLPs with a bad ECRC. More details in [2]</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Unsupported Uncorrected Error Request</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Unsupported</p></td>
<td><p><br />
This error is caused by an unexpected completion transaction as listed in [1]. The TLP is not presented to the Application Layer; the Hard IP block deletes it.</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
ACS Violation Uncorected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
ACS Violation</p></td>
<td><p><br />
Violation in Access Control Services. More details in [3]</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Internal Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Internal Uncorrected</p></td>
<td><p><br />
An error associated with a PCI Express interface that occurs within a component and which may not be attributable to a packet or event on the PCI Express interface itself or on behalf of transactions initiated on PCI Express. More details in [4]</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
MC Blocked TLP Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
MC Blocked TLP</p></td>
<td><p><br />
An error with Multicast TLP processing. More details in [5]</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Atomic Egress Blocked Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Atomic Egress Blocked</p></td>
<td><p><br />
Error with setting AtomicOp Egress Blocking bit. More details in [6]</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
TLP Prefix Blocked Uncorrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
TLP Prefix Blocked</p></td>
<td><p><br />
The TLP Prefix mechanism extends the header size by adding DWORDS to the front of headers that carry additional information. The uncorrected error reflects failure in the process. More details in [7]</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Receiver Error Status Corrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Receiver Error Status</p></td>
<td><p><br />
Receiver error at PCIe physical layer</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Bad TLP Status Corrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Bad TLP Status</p></td>
<td><p><br />
This error occurs when a LCRC verification fails or when a sequence number error occurs.</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Bad DLLP Status Corrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Bad DLLP Status</p></td>
<td><p><br />
This error occurs when a CRC verification fails.</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Replay NUM Rollover Corrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Replay NUM Rollover</p></td>
<td><p><br />
This error occurs when the replay number rolls over.</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Replay Timer Timeout Corrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Replay Timer Timeout</p></td>
<td><p><br />
This error occurs when the replay timer times out</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Advisory Non-Fatal Corrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Advisory Non-Fatal</p></td>
<td><p><br />
The error are reported and signaled as ERR_COR, ERR_NONFATAL, ERR_FATAL or not signaled at all, depending upon the role of the agent that detects the error and whether the agent implements AER as an advisory capacity to application. More details in [8]</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td><p><br />
Metric</p></td>
<td><p><br />
Corrected Internal Corrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Corrected Internal</p></td>
<td><p><br />
An error associated with a PCI Express interface that occurs within a component and which may not be attributable to a packet or event on the PCI Express interface itself or on behalf of transactions initiated on PCI Express. More details in [4]</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="odd">
<td><p><br />
Metric</p></td>
<td><p><br />
Header Log Overflow Corrected Error</p></td>
<td><p><br />
Text</p></td>
<td><p><br />
Header Log Overflow</p></td>
<td><p><br />
When a header is logged, the header is that of the first TLP that was lost or corrupted by the Uncorrectable Internal Error. More detilas in [9]</p></td>
<td><p><br />
Depends on what's exposed in sysfs and proc file systems</p></td>
<td><p><br />
</p></td>
<td><p><br />
</p></td>
</tr>
</tbody>
</table>

## Example Graph

*None yet. Add one now\!*

## Dependencies

Depends on sysfs and proc file systems

## Caveats

## History

## See also

  - [Tests Executed](https://wiki.opnfv.org/display/fastpath/PCIe+RAS+Executed+Tests)
  - [plugin metric list](https://wiki.opnfv.org/display/fastpath/PCIe+Advanced+Error+Reporting+Plugin)
  - [PCIe Errors high level design document](https://wiki.opnfv.org/display/fastpath/PCIe+Errors+High+Level+Design)
  - [PR#2733 on github](https://github.com/collectd/collectd/pull/2733)
