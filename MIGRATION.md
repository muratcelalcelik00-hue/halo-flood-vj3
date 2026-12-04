# MIGRATION: VJ Base 2.x → VJ Base 3.2.0

Kaynak: https://github.com/DrVrej/VJ-Base, etiket `v3.2.0`, commit `9be023895c1a7e35f3e486cfb614b073a49e1adb`.
Karşılaştırma: `v2.16.0` ↔ `v3.2.0`. Satır numaraları v3.2.0 kaynağından `grep` ile alındı.
"uyumluluk:" ile verilen satırlar VJ Base'in kendi geriye uyumluluk bloğu; bu port o bloğa güvenmez, kod doğrudan yeni adlarla yazıldı.

| eski ad | yeni ad | kaynaktaki dosya:satır (VJ Base v3.2.0, `lua/` altında) | not |
|---|---|---|---|
| `ENT:CustomOnInitialize() / ENT:CustomInitialize()` | `ENT:Init()` | entities/npc_vj_creature_base/init.lua:555<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1160 | Init, sağlık ayarından sonra, uyumluluk bloğundan önce çağrılır. |
| `ENT:CustomOnThink()` | `ENT:OnThink()` | entities/npc_vj_creature_base/init.lua:563<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1168 | Her tick çağrılır (2.16 ile aynı). |
| `ENT:CustomOnAcceptInput(key,activator,caller,data)` | `ENT:OnInput(key,activator,caller,data)` | entities/npc_vj_creature_base/init.lua:596<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1171 | Argümanlar aynı. |
| `ENT:CustomOnTakeDamage_OnBleed(dmginfo,hitgroup)` | `ENT:OnBleed(dmginfo,hitgroup)` | entities/npc_vj_creature_base/init.lua:873<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1170 |  |
| `ENT:CustomOnTakeDamage_BeforeDamage(dmginfo,hitgroup)` | `ENT:OnDamaged(dmginfo,hitgroup,status) status=="PreDamage"` | entities/npc_vj_creature_base/init.lua:871<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1353 | Fonksiyon başına `if status != "PreDamage" then return end` eklendi. |
| `ENT:CustomOnKilled(dmginfo,hitgroup)` | `ENT:OnDeath(dmginfo,hitgroup,status) status=="Finish"` | entities/npc_vj_creature_base/init.lua:930<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1386 |  |
| `ENT:CustomOnPriorToKilled / CustomOnInitialKilled` | `ENT:OnDeath(...) status=="Init"` | entities/npc_vj_creature_base/init.lua:930<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1380 |  |
| `ENT:CustomDeathAnimationCode(dmginfo,hitgroup)` | `ENT:OnDeath(...) status=="DeathAnim"` | entities/npc_vj_creature_base/init.lua:930<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1382 | Var olan OnDeath ile tek fonksiyonda birleştirildi. |
| `ENT:CustomOnDeath_AfterCorpseSpawned(dmginfo,hitgroup,corpse)` | `ENT:OnCreateDeathCorpse(dmginfo,hitgroup,corpse)` | entities/npc_vj_creature_base/init.lua:932<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1173 |  |
| `ENT:SetUpGibesOnDeath(dmginfo,hitgroup)` | `ENT:HandleGibOnDeath(dmginfo,hitgroup)` | entities/npc_vj_creature_base/init.lua:917<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1317 | Dönüş: true = parçalandı (ceset yok). |
| `ENT:CustomOnLeapAttack_AfterChecks(ent)` | `ENT:OnLeapAttackExecute(status,ent) status=="PreDamage"` | entities/npc_vj_creature_base/init.lua:854<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1449 |  |
| `ENT.LeapAttackVelocityForward / LeapAttackVelocityUp` | `ENT:OnLeapAttack(status,enemy) status=="Jump" -> hız döndürür` | entities/npc_vj_creature_base/init.lua:831<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1439 | Eski formül aynen yazıldı; değerler ENT.FloodLeapVelocityForward/Up adlı eklenti alanlarında (ayar değil, aynı sayılar). |
| `ENT.MeleeAttackKnockBack_Forward1/2, _Up1/2, _Right1/2` | `ENT:MeleeAttackKnockbackVelocity(ent)` | entities/npc_vj_creature_base/init.lua:719<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1400 | Değerler ENT.FloodKnockback tablosunda (VJ.SET), formül aynı. |
| `ENT.RangeUseAttachmentForPos / RangeUseAttachmentForPosID` | `ENT:RangeAttackProjPos(projectile)` | entities/npc_vj_creature_base/init.lua:795<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1417 |  |
| `ENT:RangeAttackCode_GetShootPos(projectile)` | `ENT:RangeAttackProjVel(projectile)` | entities/npc_vj_creature_base/init.lua:800<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1426 |  |
| `self:CalculateProjectile("Curve",start,target,str)` | `VJ.CalculateTrajectory(self,ene,"CurveOld",start,target,str)` | vj_base/funcs.lua:497<br>uyumluluk: vj_base/funcs.lua:933 | Eski "Curve" = yeni "CurveOld" (funcs.lua uyumluluk fonksiyonu böyle çeviriyor). |
| `self:MeleeAttackCode()` | `self:ExecuteMeleeAttack()` | entities/npc_vj_creature_base/init.lua:2449 |  |
| `self:RangeAttackCode()` | `self:ExecuteRangeAttack()` | entities/npc_vj_creature_base/init.lua:2623 |  |
| `self:VJ_ACT_PLAYACTIVITY(anim,lock,lockTime,face,...)` | `self:PlayAnim(anim,lock,lockTime,face,...)` | vj_base/ai/core.lua:631 | Argüman sırası aynı. |
| `self:VJ_DecideSoundPitch(p1,p2)` | `self:GetSoundPitch(VJ.SET(p1,p2)) / GetSoundPitch(self.FootstepSoundPitch)` | vj_base/ai/core.lua:940<br>uyumluluk: vj_base/ai/core.lua:3525 | 2.16 math.random(p1,p2) yapıyordu; VJ.SET ile aynı aralık. |
| `self:VJ_GetNearestPointToEntityDistance(ent,c)` | `VJ.GetNearestDistance(self,ent,c)` | vj_base/funcs.lua:172<br>uyumluluk: vj_base/ai/core.lua:3528 |  |
| `self:VJ_TASK_GOTO_LASTPOS(task)` | `self:SCHEDULE_GOTO_POSITION(task)` | vj_base/ai/schedules.lua:23 |  |
| `ENT:CustomOnPrimaryAttack_BeforeShoot() (silah)` | `SWEP:OnPrimaryAttack(status,statusData) status=="Init"` | weapons/weapon_vj_base/shared.lua:215<br>uyumluluk: weapons/weapon_vj_base/shared.lua:331 |  |
| `ENT:Initialize() (client, shared.lua)` | `ENT:Init() (client)` | entities/npc_vj_creature_base/shared.lua:64 | 3.2 tabanı client tarafında Initialize içinde Init çağırıyor; Initialize ezilirse taban kodu çalışmaz. |
| `VJ_PICK / VJ_PICKRANDOMTABLE` | `VJ.PICK` | vj_base/funcs.lua:28<br>uyumluluk: autorun/vj_base_autorun.lua:291 |  |
| `VJ_EmitSound` | `VJ.EmitSound` | vj_base/funcs.lua:89<br>uyumluluk: autorun/vj_base_autorun.lua:297 |  |
| `VJ_CreateSound` | `VJ.CreateSound` | vj_base/funcs.lua:74<br>uyumluluk: autorun/vj_base_autorun.lua:296 |  |
| `VJ_STOPSOUND` | `VJ.STOPSOUND` | vj_base/funcs.lua:70<br>uyumluluk: autorun/vj_base_autorun.lua:292 |  |
| `VJ_HasValue` | `VJ.HasValue` | vj_base/funcs.lua:54<br>uyumluluk: autorun/vj_base_autorun.lua:294 |  |
| `VJ_Color2Byte` | `VJ.Color2Byte` | vj_base/funcs.lua:851<br>uyumluluk: autorun/vj_base_autorun.lua:295 |  |
| `util.VJ_SphereDamage` | `VJ.ApplyRadiusDamage` | vj_base/funcs.lua:695<br>uyumluluk: autorun/vj_base_autorun.lua:304 | Argüman sırası aynı. |
| `VJ_AnimationExists` | `VJ.AnimExists` | vj_base/funcs.lua:310<br>uyumluluk: autorun/vj_base_autorun.lua:298 |  |
| `VJ_GetSequenceDuration` | `VJ.AnimDuration` | vj_base/funcs.lua:351<br>uyumluluk: autorun/vj_base_autorun.lua:299 |  |
| `self:DecideAnimationLength(anim,override,decrease)` | `VJ.AnimDurationEx(self,anim,override,decrease)` | vj_base/funcs.lua:382 |  |
| `VJ.AddAddonProperty` | `VJ.AddPlugin` | autorun/vj_controls.lua:16<br>uyumluluk: autorun/vj_controls.lua:194 |  |
| `obj_vj_npccontroller` | `obj_vj_controller (VJCE_Player, SetControlledNPC, StartControlling)` | entities/obj_vj_controller/init.lua:216 |  |
| `ENT.BloodColor = "Yellow"` | `ENT.BloodColor = VJ.BLOOD_COLOR_YELLOW` | entities/npc_vj_creature_base/init.lua:175<br>vj_base/enums.lua:145 | Değer yine "Yellow" metni. |
| `ENT.CustomBlood_Particle` | `ENT.BloodParticle` | entities/npc_vj_creature_base/init.lua:181<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1307 |  |
| `ENT.VJC_Data` | `ENT.ControllerParams` | entities/npc_vj_creature_base/init.lua:28<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1256 |  |
| `ENT.HasFootStepSound` | `ENT.HasFootstepSounds` | entities/npc_vj_creature_base/init.lua:336<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1186 |  |
| `ENT.FootStepPitch1/2` | `ENT.FootstepSoundPitch (VJ.SET)` | entities/npc_vj_creature_base/init.lua:511<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1187 |  |
| `ENT.FootStepSoundLevel` | `ENT.FootstepSoundLevel` | entities/npc_vj_creature_base/init.lua:472<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1188 |  |
| `ENT.FootStepTimeRun / FootStepTimeWalk` | `ENT.FootstepSoundTimerRun / FootstepSoundTimerWalk` | entities/npc_vj_creature_base/init.lua:339<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1190 |  |
| `ENT.GibOnDeathDamagesTable = {"All"}` | `ENT.GibOnDeathFilter = false` | entities/npc_vj_creature_base/init.lua:239<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1310 |  |
| `ENT.HasDeathRagdoll` | `ENT.HasDeathCorpse` | entities/npc_vj_creature_base/init.lua:228<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1293 |  |
| `ENT.HasGibOnDeath` | `ENT.CanGibOnDeath` | entities/npc_vj_creature_base/init.lua:238<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1295 |  |
| `ENT.WaitBeforeDeathTime` | `ENT.DeathDelayTime` | entities/npc_vj_creature_base/init.lua:214<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1292 |  |
| `ENT.VJ_IsHugeMonster` | `ENT.VJ_ID_Boss` | entities/npc_vj_creature_base/init.lua:186<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1288 |  |
| `ENT.Immune_AcidPoisonRadiation` | `ENT.Immune_Toxic` | entities/npc_vj_creature_base/init.lua:192<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1181 |  |
| `ENT.Immune_Physics = true` | `self:SetPhysicsDamageScale(0) (Init içinde)` | entities/npc_vj_creature_base/init.lua:1217 | 3.2 tabanı da aynı şeyi yapıyor. |
| `ENT.RangeAttackEntityToSpawn` | `ENT.RangeAttackProjectiles` | entities/npc_vj_creature_base/init.lua:290<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1237 |  |
| `ENT.RangeDistance` | `ENT.RangeAttackMaxDistance` | entities/npc_vj_creature_base/init.lua:298<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1238 |  |
| `ENT.RangeToMeleeDistance` | `ENT.RangeAttackMinDistance` | entities/npc_vj_creature_base/init.lua:297<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1239 |  |
| `ENT.NextRangeAttackTime_DoRand = false` | `(silindi)` | entities/npc_vj_creature_base/init.lua:302<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1229 | false iken etkisizdi; sabit süre korunur. |
| `ENT.LeapDistance` | `ENT.LeapAttackMaxDistance` | entities/npc_vj_creature_base/init.lua:319<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1240 |  |
| `ENT.LeapToMeleeDistance` | `ENT.LeapAttackMinDistance` | entities/npc_vj_creature_base/init.lua:318<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1241 |  |
| `ENT.NextLeapAttackTime + NextLeapAttackTime_DoRand` | `ENT.NextLeapAttackTime = VJ.SET(a,b)` | entities/npc_vj_creature_base/init.lua:325<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1227 |  |
| `ENT.AllowMovementJumping / MaxJumpLegalDistance` | `ENT.JumpParams = {Enabled, MaxRise, MaxDrop, MaxDistance}` | entities/npc_vj_creature_base/init.lua:54<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1287 |  |
| `ENT.AttackProps = false` | `ENT.PropInteraction = "OnlyPush"` | entities/npc_vj_creature_base/init.lua:166<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1131 |  |
| `ENT.SoundTbl_OnKilledEnemy` | `ENT.SoundTbl_KilledEnemy` | entities/npc_vj_creature_base/init.lua:419<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1198 |  |
| `ENT.DisableFindEnemy` | `ENT.EnemyDetection (tersi)` | entities/npc_vj_creature_base/init.lua:85<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1184 |  |
| `ENT.FindEnemy_UseSphere` | `ENT.SightAngle = 360` | entities/npc_vj_creature_base/init.lua:41<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1304 |  |
| `ENT.FindEnemy_CanSeeThroughWalls` | `ENT.EnemyXRayDetection` | entities/npc_vj_creature_base/init.lua:87<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1183 |  |
| `ENT.AnimTbl_IdleStand / AnimTbl_Walk / AnimTbl_Run` | `self.AnimationTranslations[ACT_IDLE/ACT_WALK/ACT_RUN]` | vj_base/ai/core.lua:485 | Uyumluluk yok; doğrudan çeviri tablosuna yazıldı. |
| `self.MeleeAttacking / RangeAttacking / LeapAttacking` | `self.AttackType == VJ.ATTACK_TYPE_MELEE/RANGE/LEAP` | vj_base/enums.lua:69 |  |
| `self.CurrentAttackAnimation` | `self.AttackAnim` | entities/npc_vj_creature_base/init.lua:2229 |  |
| `self.VJ_NoTarget` | `AddFlags/RemoveFlags(FL_NOTARGET)` | - | GMod motor bayrağı; 3.2 kaynağında VJ_NoTarget yok. |
| `self:VJ_SetSchedule / self.DisableSelectSchedule` | `self:SetState(VJ_STATE_ONLY_ANIMATION_NOATTACK) / self:SetState()` | vj_base/ai/core.lua:910 |  |
| `self.MyEnemy` | `self:GetEnemy()` | - | Kullanılmıyordu, silindi. |
| `Shell "VJ_Weapon_ShotgunShell1"` | `"ShotgunShellEject"` | weapons/weapon_vj_base/shared.lua:158<br>uyumluluk: weapons/weapon_vj_base/shared.lua:302 | VJ özel kovan efekti 3.2'de yok. |
| `obj_vj_tank_shell` | `obj_vj_rocket` | entities/obj_vj_rocket.lua:10 | Aynı hasar/yarıçap. |
| `ENT:CustomOnInitialize() (mermi)` | `ENT:Init()` | entities/obj_vj_projectile_base/init.lua:78 |  |
| `ENT:CustomOnThink() (mermi)` | `ENT:OnThink()` | entities/obj_vj_projectile_base/init.lua:80 |  |
| `ENT:CustomPhysicsObjectOnInitialize(phys)` | `ENT:InitPhys() (true döner = taban fiziğini ez)` | entities/obj_vj_projectile_base/init.lua:76 | phys nesnesi self:GetPhysicsObject() ile alınır. |
| `ENT:CustomOnDoDamage(data,phys,hitents)` | `ENT:OnDealDamage(data,phys,hitEnts)` | entities/obj_vj_projectile_base/init.lua:88 | hitEnts false olabilir; kontrol eklendi. |
| `ENT:DeathEffects(data,phys)` | `ENT:OnDestroy(data,phys)` | entities/obj_vj_projectile_base/init.lua:90 |  |
| `ENT.DecalTbl_DeathDecals` | `ENT.CollisionDecal` | entities/obj_vj_projectile_base/init.lua:16 |  |
| `ENT.IdleSoundPitch1/2` | `ENT.IdleSoundPitch = VJ.SET(a,b)` | entities/obj_vj_projectile_base/init.lua:63 |  |
| `ENT.EntitiesToSpawn{EntityName,SpawnPosition={vForward,vRight,vUp}}` | `ENT.EntitiesToSpawn{SpawnPosition=Vector(f,r,u)}` | entities/obj_vj_spawner_base/init.lua:19 |  |

## Karşılığı bulunamayanlar

| eski ad | durum |
|---|---|
| `ENT.CallForBackUpOnDamageDistance` | bulunamadı: 3.2'de mesafe otomatik (max(800, boy*12)), alan yok. |
| `ENT.CallForBackUpOnDamageLimit` | bulunamadı: 3.2'de sınır sabit 4, alan yok. |
| `ENT.BeforeMeleeAttackSounds_WaitTime` | bulunamadı: Alan yok. |
| `ENT.MeleeAttackAnimationAllowOtherTasks` | bulunamadı: Alan yok. |
| `self.CanDoCertainAttack` | bulunamadı: Fonksiyon yok. |
| `vj_base/sprites/vj_glow1.vmt, VJ_Base/sprites/vj_trial1.vmt` | bulunamadı: 3.2 içinde yok (glow.vmt / trail.vmt var). file.Exists ile yedek yol. |
| `particles/vj_impact1.pcf (vj_impact1_red, vj_impact1_purple)` | bulunamadı: 3.2 içinde yok. blood_impact_red_01 / vj_blood_impact_purple kullanıldı. |

## Doğrulama listesi

Port bitince buraya eklenecek (her VJ adı için doğrulandı / yok).
