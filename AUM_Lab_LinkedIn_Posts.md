# LinkedIn Posts: Azure Update Manager Lab

Pick whichever angle fits the day. Each one stands alone.

---

## Post 1: The "things broke and I fixed it" post

I shut down my Azure lab to save money between sessions. Came back a few days later and my domain controller and both member servers were just... gone. Deleted, not stopped.

Cue Terraform yelling at me about drift.

Spent the next hour walking through the recovery start to finish. Pulled the admin password back out of Key Vault instead of trying to remember it. Reapplied Terraform. Watched Active Directory get promoted all over again. Then RDP wouldn't connect no matter what I tried, turned out my network was silently blocking port 3389 (this is apparently common now, learned something new).

Fixed it with Azure Bastion instead of fighting my router.

None of this was in the plan for the day. All of it is now documented in the SOP.

If you're learning cloud infrastructure, this is the part nobody shows you in tutorials. The lab working on the first try teaches you syntax. The lab breaking and you fixing it teaches you the job.

#Azure #Terraform #CloudEngineering #InfrastructureAsCode

---

## Post 2: The technical build post

Wrapped up my Azure Update Manager lab this week. Built the whole thing with modular Terraform, four separate modules for networking, Key Vault, compute, and update management.

What it actually does:
- Stands up a domain controller and two member servers from scratch
- Auto-enrolls every VM into patch assessment through Azure Policy
- Runs a weekly maintenance window that only touches Critical and Security patches
- Exports a JSON compliance report you could actually hand to someone or feed into a SIEM

The part I liked most was writing the validation script. It signs in, checks each VM's patch status, prints pass or fail, and drops a report file. Found and fixed a bug in my own script along the way (turns out the cmdlet I was calling doesn't actually exist in the Az module, good reminder to test everything, even your own code).

Repo and full SOP linked below if you want to see how it's put together.

#Azure #PowerShell #Terraform #PatchManagement #CloudSecurity

---

## Post 3: The career pivot post

Twenty plus years in RF and telecom, now building Azure labs on nights and weekends.

This week's project was Azure Update Manager, basically building an automated patching system: domain controller, two servers, weekly patch schedule, compliance reporting, the whole loop.

Somewhere in the middle of it my test VMs got deleted (my own fault, trying to save on Azure costs) and I had to recover the whole environment from Terraform state. Old field engineer instincts kicked right in: don't panic, isolate the problem, check one layer at a time. Turns out troubleshooting a broken domain join isn't that different from troubleshooting a flapping site link on a P25 network. Different tools, same brain.

Still finding out how much of my background actually transfers to this world. More than I expected.

#CareerChange #Azure #Veteran #CloudEngineering

---

## Post 4: The short, punchy one

Deleted my own lab environment by accident this week. Rebuilt it, fixed a bug in my own PowerShell script, and got locked out of RDP by my own network on top of it.

Not exactly the smooth demo you plan for. But it's the most I've learned from a single lab session yet.

Azure Update Manager, done. Full writeup and repo in the comments.

#Azure #Terraform #LearnInPublic

---

### Notes for you
- Post 1 and 4 work well paired with a screenshot of the terraform apply output or the ALL PASS validation result.
- Post 2 is the one to pair with your carousel graphics, it's built for that.
- Post 3 leans hardest into the veteran/career pivot angle, good one for recruiter eyes.
- Swap "this week" for the actual timeframe before you post, since we did this across a couple sessions.
