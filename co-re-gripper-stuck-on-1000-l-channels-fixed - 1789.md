# CO-RE gripper stuck on 1000µl channels (fixed)

- **Topic URL:** https://labautomation.io/t/co-re-gripper-stuck-on-1000-l-channels-fixed/1789
- **Topic ID:** 1789
- **Total Posts:** 3

---

## [Question #1] Ediagnostics (@Ediagnostics)
*Posted: 2023-07-04T21:10:20.052Z*

Hello all,

I am here once again requesting how to solve an issue. One of our methods wasn’t closed properly due to an error in a run on our Hamilton Vantage. Because of this the CO-RE gripper was not put back in its default position.

When the system initializes now, it doesn’t know/recognize that the CO-RE gripper is still attached to the 1000µl channels and always aborts initialization because it can’t move.

Is there any way to fix this? I am not aware of offloading the CO-RE gripper in any other way then using Initialize. The system asks for ‘is there any indication for a collision’, but this doesn’t seem to do anything in regards to the CO-RE gripper. I have reached out to official support but haven’t had a response yet and the system cannot do anything right now because of this.

Kind regards,  
Ed

---

## [Reply #2] Jason DesRosiers (@JDesRo)
*Posted: 2023-07-05T12:25:53.681Z*

This should help.

Should just pop off once the squeezer is released. Place back in the core gripper nest.

![9db55aff100dc1403b6011222b8de010fc16eb6f_2_375x500](images/1789_001_7696376ba85af62ff6900f5cc6b3ac7d2fec322c.jpeg)

---

## [Reply #3] Ediagnostics (@Ediagnostics)
*Posted: 2023-07-05T14:14:41.656Z*

Hey,

Thanks, this is also what support recommended to me to let the gripper go. I was almost going to do this but luckily they ended up suggesting using TeamViewer and using their service software to loosen the channels one by one. This way I could catch it and put it back in the resting position.

Cheers,  
Ed

---
