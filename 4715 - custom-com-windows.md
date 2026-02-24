# Custom COM Windows

- **Topic URL:** https://labautomation.io/t/custom-com-windows/4715
- **Topic ID:** 4715
- **Total Posts:** 6

---

## [Question #1] zachary.milot (@zachary.milot)
*Posted: 2024-10-15T14:45:25.536Z*

Dear fellow Lab Automators,

I’m curious to know if anyone has experience building custom COM objects or windows within Venus, similar to the AswStatusDialog, which dynamically displays line items based on function calls to the library. While I’m not deeply familiar with C-like languages or native Windows application development, I see this as an opportunity to expand my knowledge, and I’m hoping to learn from this community’s experience.

Specifically, I’m looking to graph real-time data using built-in Microsoft tools, like the **Windows Forms Chart object** ([reference](https://stackoverflow.com/questions/38713649/how-could-i-display-a-graph-on-windowsforms)). The library I envision would have three core methods: (1) initialize the graph and axis data, along with the window title; (2) append data dynamically to the graph; and (3) terminate and clean up the object.

While I realize this could easily be accomplished using a Python integration, I’m particularly interested in seeing if this can be done using native Windows options—especially in setups where access to third-party tools or compilers may be restricted or impractical.

Additionally, I’m aware that in Venus 6, AswStatusDialog has been deprecated. If anyone knows what has replaced it or has suggestions for how to future-proof a solution like this, I’d greatly appreciate your insights!

Best regards,  
Zachary Milot

---

## [Reply #2] Eric Sindelar (@EricSindelar_Hamilton)
*Posted: 2024-10-15T15:26:04.329Z*

The functionalities from the ASW Status Dialogs are now found in the ASW Custom Dialogs. Use version [1.1.4](https://download.hamiltonsupport.com/wl/?id=dRvBtM7Ko4e9GXsnBdU6u2PkAJsw2N3O) for VENUS 6 and above.

![image](images/4715_001_ffd690866ff00e81be9656262abfb281b11cb9cf.png)

See this post for more info -

![](images/4715_002_48.png)
[ASW Status Dialog 1.1.4/V6 GUI Issues](https://labautomation.io/t/asw-status-dialog-1-1-4-v6-gui-issues/4399) [Venus Questions](/c/hamilton-venus/venus-questions/31)

> Hey folks, I’ve got a dialog issue I can’t puzzle out. I’m trying to use the ASW Status Dialog library to update operators during the run, but when I run the method in question with new GUI, I get this abort error with “VENUS execution ended abruptly”, with no info in the trace as to why it aborted:
> [Screenshot 2024-08-20 162938]
> Also, it doesn’t “fully” abort the run; the GUI still shows them as running, despite saying “aborted” on the run control screen. The runs that finished/aborted succes…

---

## [Reply #3] zachary.milot (@zachary.milot)
*Posted: 2024-10-15T16:33:18.797Z*

Great tip about what to do for Venus 6! I was also wondering if anyone has custom built their own dialogs such as dialogs with graphics, graphs, charts, etc for realtime data visualization using this or some other way to do this as the backbone.

Basically we could have a python and matplotlib to auto graph this data but I want to see if there is a way to natively bring up a window using HSL and Windows .NET/C to be able to do the same thing. And preferably do it in a way which can also utilize a ASW Status Dialog in tandem in an ideal world!

---

## [Reply #4] bowlineknot (@bowlineknot)
*Posted: 2024-10-15T19:40:58.576Z*

I haven’t looked at the method, but the Hamilton Liquid Verification Kit method has the graph and chart functionality that you are looking for. There’s a table of data, and graph of data, all updated in real time as the data is measured.

---

## [Reply #5] Huajiang Wei (@Huajiang)
*Posted: 2024-10-16T01:27:05.564Z*

The easiest way to write a COM object is C#, you can find many documents on web. With a interface/class and some attributes, you can write a COM object in several minutes. And also in C#, you can use the WnForm and windows form chart object to display GUI and chart.

[![image](images/4715_001_0efc33c8a59624312b7b63a1dbff7cc91dab69f3_2_570x499.png)

image1018×892 74.4 KB](images/4715_001_0efc33c8a59624312b7b63a1dbff7cc91dab69f3_2_570x499.png "image")

---

## [Reply #6] tarun.chapman (@tarun.chapman)
*Posted: 2024-10-16T10:56:18.600Z*

I’ve done some things with COM in Venus; nothing directly related to what you’re talking about but similar enough that I’d be happy to work with you on it if you would like. What I’ve done so far has been primarily just for fun, which was making libraries to control Opentrons modules or the Fluent Control software via Venus (not for actual use), though I have also used it to make “Mermaid” diagrams directly from Venus. What you want definitely sounds doable and interesting so if you would like to chat more about developing it do let me know.

---
