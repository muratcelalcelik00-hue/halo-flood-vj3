# MIGRATION: VJ Base 2.x → VJ Base 3.2.0

Kaynak: https://github.com/DrVrej/VJ-Base, etiket `v3.2.0`, commit `9be023895c1a7e35f3e486cfb614b073a49e1adb`.
Karşılaştırma: `v2.16.0` ↔ `v3.2.0`. Satır numaraları v3.2.0 kaynağından `grep` ile alındı.
"uyumluluk:" ile verilen satırlar VJ Base'in kendi geriye uyumluluk bloğu; bu port o bloğa güvenmez, kod doğrudan yeni adlarla yazıldı.

| eski ad | yeni ad | kaynaktaki dosya:satır (VJ Base v3.2.0, `lua/` altında) | not |
|---|---|---|---|
| `ENT:CustomOnInitialize() / ENT:CustomInitialize()` | `ENT:Init()` | entities/npc_vj_creature_base/init.lua:555<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1160 | Init, sağlık ayarından sonra, uyumluluk bloğundan önce çağrılır. |
| `ENT:CustomOnThink()` | `ENT:OnThink()` | entities/npc_vj_creature_base/init.lua:563<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1168 | Her tick çağrılır (2.16 ile aynı). |
| `ENT:CustomOnAcceptInput(key,activator,caller,data)` | `ENT:OnInput(key,activator,caller,data)` | vj_base/ai/core.lua:1639<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1171 | Argümanlar aynı. |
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
| `self:VJ_DecideSoundPitch(100,110)` | `self:GetSoundPitch(VJ.SET(100,110))` | vj_base/ai/core.lua:940<br>uyumluluk: vj_base/ai/core.lua:3525 | 2.16 math.random(p1,p2) yapıyordu; VJ.SET ile aynı aralık. |
| `self:VJ_DecideSoundPitch(self.FootStepPitch1,self.FootStepPitch2)` | `self:GetSoundPitch(false)` | vj_base/ai/core.lua:941<br>uyumluluk: vj_base/ai/core.lua:3525 | FootStepPitch1/2 2.16 tabanında hiç yoktu (nil), yani 2.16 genel perdeyi (GeneralSoundPitch, 90-100, sabit) kullanıyordu. 3.2'de false = genel perde (MainSoundPitch 90-100, sabit). |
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
| `victim:DecideAnimationLength(anim,false)` | `VJ.AnimDuration(victim,anim) /victim:GetPlaybackRate()` | vj_base/funcs.lua:351 | 2.16 DecideAnimationLength(anim,false) tam olarak bunu yapıyordu; VJ.AnimDurationEx VJ olmayan NPC'de AnimPlaybackRate bulamaz. |
| `VJ.AddAddonProperty` | `VJ.AddPlugin` | autorun/vj_controls.lua:16<br>uyumluluk: autorun/vj_controls.lua:194 |  |
| `obj_vj_npccontroller` | `obj_vj_controller (VJCE_Player, SetControlledNPC, StartControlling)` | entities/obj_vj_controller/init.lua:216 |  |
| `ENT.BloodColor = "Yellow"` | `ENT.BloodColor = VJ.BLOOD_COLOR_YELLOW` | entities/npc_vj_creature_base/init.lua:175<br>vj_base/enums.lua:145 | Değer yine "Yellow" metni. |
| `ENT.CustomBlood_Particle` | `ENT.BloodParticle` | entities/npc_vj_creature_base/init.lua:181<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1307 |  |
| `ENT.VJC_Data` | `ENT.ControllerParams` | entities/npc_vj_creature_base/init.lua:28<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1256 |  |
| `ENT.HasFootStepSound` | `ENT.HasFootstepSounds` | entities/npc_vj_creature_base/init.lua:336<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1186 |  |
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
| `npc.DisableFindEnemy = true/false (oyun sırasında)` | `npc.EnemyDetection = false/true` | vj_base/ai/core.lua:2348<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1184 | Uyumluluk satırı yalnızca doğuşta çalışır; sonradan değiştirmek için yeni ad şart. |
| `npc.DisableSelectSchedule = true/false` | `npc:SetState(VJ_STATE_ONLY_ANIMATION_NOATTACK) / npc:SetState()` | vj_base/ai/core.lua:910<br>vj_base/ai/schedules.lua:355 | Kalkma animasyonu boyunca yalnızca animasyon görevleri çalışır. |
| `npc.FindEnemy_UseSphere = true (doğuştan sonra)` | `npc.SightAngle = 360` | entities/npc_vj_creature_base/init.lua:1625<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1304 | Taban SightAngle değerini doğuştan 0.1 sn sonra uygular. |
| `npc.FindEnemy_CanSeeThroughWalls = true (doğuştan sonra)` | `npc.EnemyXRayDetection = true` | vj_base/ai/core.lua:2348<br>uyumluluk: entities/npc_vj_creature_base/init.lua:1183 |  |
| `controller.TheController = ply` | `(silindi) controller.VJCE_Player = ply` | entities/obj_vj_controller/init.lua:52 | 3.2 kontrolcüsü yalnızca VJCE_Player okur. |
| `VJ_TheControllerEntity:StopControlling()` | `aynı ad` | entities/obj_vj_controller/init.lua:527 |  |
| `ENT.Model (spawner, popcan = görünmez)` | `aynı ad` | entities/obj_vj_spawner_base/init.lua:193 |  |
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
| `SWEP.AnimationType, SWEP.Reload_TimeUntilFinished, SWEP.NextIdle_Deploy, SWEP.NextIdle_PrimaryAttack, SWEP.Secondary.PlayerDamage` | bulunamadı: 2.16 tabanında da yoktu (ölü alan); 3.2'de de yok. Silindi. |
| `ENT.DefaultSoundTbl_FootStep (enfekte kurban)` | bulunamadı: 2.16 tabanında da yoktu; 3.2'de de yok. O dal silindi, SoundTbl_FootStep dalı duruyor. |
| `self.DidWeaponAttackAimParameter (Combat Form)` | bulunamadı: 2.16'da yalnızca insan tabanında vardı, yaratık tabanında ölüydü; 3.2'de yok. Silindi. |
| `ses: vj_gib/*.wav, vj_acid/acid_idle1.wav, vj_impact_metal/bullet_metal/*.wav` | bulunamadı: VJ Base 3.2'de bu klasörler yok (3.2 sesleri sound/vj_base/ altında). Kural gereği yollar değiştirilmedi; bu sesler 3.2 ile sessiz kalır, Lua hatası vermez. |
| `vj_base/sprites/vj_glow1.vmt, VJ_Base/sprites/vj_trial1.vmt` | bulunamadı: 3.2 içinde yok (glow.vmt / trail.vmt var). file.Exists ile yedek yol. |
| `particles/vj_impact1.pcf (vj_impact1_red, vj_impact1_purple)` | bulunamadı: 3.2 içinde yok. blood_impact_red_01 / vj_blood_impact_purple kullanıldı. |

## Doğrulama listesi

Yöntem: `cikti/halo_flood_vj3/lua` altındaki her `ENT.x`, `ENT:x`, `SWEP.x`, `self.x`, `self:x`, `VJ.x` ve `VJ_x` adı (yorumlar ve dizgiler hariç) VJ Base v3.2.0 `lua/` kaynağında arandı. Bulunamayanlar: eklentinin kendi tanımladığı adlar (ama v2.16.0 tabanında `ENT.x =` / `function ENT:x` olarak tanımlı olanlar "yok" sayılır, yani eski VJ adı kaçmışsa yakalanır) ve GMod motorunun kendi fonksiyonları.

Sonuç: **doğrulandı 311, eklentinin kendi adı 182, GMod motoru 16, yok 0**.

Ek kontroller:

- glualint 1.30.0 (FPtje/GLuaFixer sürüm dosyası `glualint-1.30.0-x86_64-linux.zip`): `glualint lint cikti/halo_flood_vj3/lua` → 0 `[Error]` (sözdizimi hatası yok); yalnızca orijinalde de bulunan stil uyarıları.
- Dosya yapısı: `original/lua` ve `cikti/halo_flood_vj3/lua` aynı 73 dosya, aynı klasörler.
- Model/ses/doku yolları: orijinaldeki 711 yolun hepsi aynı dosyalarda duruyor. Eklenen tek dizgiler sprite yedekleri: `vj_base/sprites/glow.vmt`, `vj_base/sprites/trail.vmt` ve `file.Exists` için `materials/...` kontrol yolları (eski yol kullanılmaya devam ediyor, yoksa yedeğe düşüyor).
- VJ Base 3.2 uyumluluk bloğunun (creature init.lua 1157–1530) kontrol ettiği 164 eski adın hiçbiri çıktıda geçmiyor; port bu bloğa dayanmıyor.

| ad | tür | eklentide ilk geçtiği yer | durum | v3.2.0 kaynağı |
|---|---|---|---|---|
| `AcceptInput` | ENT/SWEP/self alanı-fonksiyonu | entities/prop_vj_flood_youdied/init.lua:61 | doğrulandı | entities/obj_vj_bullseye.lua:62 |
| `Accuracy` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle/init.lua:14 | doğrulandı | entities/npc_vj_human_base/init.lua:2630 |
| `Activated` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:45 | doğrulandı | entities/obj_vj_bullseye.lua:37 |
| `AddEffects` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:464 | GMod motoru | Entity:AddEffects |
| `AddFlags` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:809 | doğrulandı | entities/npc_vj_creature_base/init.lua:1686 |
| `AddGestureSequence` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:345 | doğrulandı | vj_base/ai/core.lua:767 |
| `AdjustedValues` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:333 | eklentinin kendi adı | - |
| `AdminOnly` | ENT/SWEP/self alanı-fonksiyonu | entities/prop_vj_flood_youdied/shared.lua:13 | doğrulandı | entities/sent_vj_ply_healthkit.lua:16 |
| `AdminSpawnable` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/shared.lua:10 | GMod motoru | ENT/SWEP.AdminSpawnable |
| `AI_Director` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:316 | eklentinin kendi adı | - |
| `AI_RefreshTime` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:123 | eklentinin kendi adı | - |
| `AllowIgnition` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:35 | doğrulandı | entities/npc_vj_creature_base/init.lua:187 |
| `AlwaysHaveCamo` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:142 | eklentinin kendi adı | - |
| `AmountCheck` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:202 | eklentinin kendi adı | - |
| `AnimationTranslations` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:665 | doğrulandı | entities/npc_vj_creature_base/init.lua:1585 |
| `AnimPlaybackRate` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:536 | doğrulandı | vj_base/ai/core.lua:145 |
| `AnimTbl_Death` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:61 | doğrulandı | entities/npc_vj_creature_base/init.lua:223 |
| `AnimTbl_Idle` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_needler/shared.lua:56 | doğrulandı | weapons/weapon_vj_base/shared.lua:99 |
| `AnimTbl_LeapAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:41 | doğrulandı | entities/npc_vj_creature_base/init.lua:314 |
| `AnimTbl_MeleeAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:34 | doğrulandı | entities/npc_vj_creature_base/init.lua:255 |
| `AnimTbl_RangeAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_mortar/init.lua:30 | doğrulandı | entities/npc_vj_creature_base/init.lua:292 |
| `AttachEnt` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle_dead/init.lua:64 | eklentinin kendi adı | - |
| `AttackAnim` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:525 | doğrulandı | vj_base/ai/core.lua:152 |
| `AttackAnimDuration` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:526 | doğrulandı | vj_base/ai/core.lua:153 |
| `AttackAnimTime` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:527 | doğrulandı | vj_base/ai/core.lua:154 |
| `AttackSeed` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:521 | doğrulandı | vj_base/ai/core.lua:149 |
| `AttackState` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:524 | doğrulandı | vj_base/ai/core.lua:151 |
| `AttackType` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:176 | doğrulandı | vj_base/ai/core.lua:150 |
| `AttemptSpawn` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:179 | eklentinin kendi adı | - |
| `Author` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/shared.lua:4 | doğrulandı | entities/npc_vj_creature_base/shared.lua:4 |
| `AutomaticFrameAdvance` | ENT/SWEP/self alanı-fonksiyonu | entities/prop_vj_flood_youdied/shared.lua:14 | doğrulandı | entities/npc_vj_creature_base/shared.lua:7 |
| `Base` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/shared.lua:1 | doğrulandı | entities/npc_vj_creature_base/shared.lua:1 |
| `Behavior` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_egg/init.lua:12 | doğrulandı | entities/npc_vj_creature_base/init.lua:82 |
| `BioMass` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:122 | eklentinin kendi adı | - |
| `Bleeds` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:257 | doğrulandı | entities/npc_vj_creature_base/init.lua:174 |
| `BloodColor` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:16 | doğrulandı | entities/npc_vj_creature_base/init.lua:175 |
| `BloodParticle` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:15 | doğrulandı | entities/npc_vj_creature_base/init.lua:181 |
| `Bonemerge` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:335 | eklentinin kendi adı | - |
| `BonemergeEditor` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:334 | eklentinin kendi adı | - |
| `BreathSoundLevel` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_egg/init.lua:66 | doğrulandı | entities/npc_vj_creature_base/init.lua:473 |
| `CallForHelpDistance` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:29 | doğrulandı | entities/npc_vj_creature_base/init.lua:120 |
| `Camo` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:806 | eklentinin kendi adı | - |
| `CamoMeter` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:143 | eklentinin kendi adı | - |
| `CamoRegenTime` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:12 | eklentinin kendi adı | - |
| `CanChaseWeapon` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:135 | eklentinin kendi adı | - |
| `CanDoFloodCheck` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:155 | eklentinin kendi adı | - |
| `CanDoInfection` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:129 | eklentinin kendi adı | - |
| `CanGibOnDeath` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:37 | doğrulandı | entities/npc_vj_creature_base/init.lua:238 |
| `CanRegenCamo` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:11 | eklentinin kendi adı | - |
| `CanScale` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:184 | eklentinin kendi adı | - |
| `CanShootEnemy` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:204 | eklentinin kendi adı | - |
| `CanSpawnWithWeapon` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:81 | eklentinin kendi adı | - |
| `CanTurnWhileStationary` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_egg/init.lua:11 | doğrulandı | entities/npc_vj_creature_base/init.lua:61 |
| `CapabilitiesAdd` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:66 | doğrulandı | entities/npc_vj_creature_base/init.lua:1592 |
| `CarrierExplode` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:157 | eklentinin kendi adı | - |
| `CarrierGibs` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:77 | eklentinin kendi adı | - |
| `Category` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/shared.lua:8 | doğrulandı | entities/npc_vj_creature_base/shared.lua:6 |
| `ChaseWeapon` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:136 | eklentinin kendi adı | - |
| `CheckNodeVisibility` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:213 | eklentinin kendi adı | - |
| `CheckSurvivorDistance` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:127 | eklentinin kendi adı | - |
| `CI_MaxInfected` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:71 | eklentinin kendi adı | - |
| `CI_MaxMobSpawn` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:72 | eklentinin kendi adı | - |
| `CI_MobChance` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:68 | eklentinin kendi adı | - |
| `CI_MobCooldownMax` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:70 | eklentinin kendi adı | - |
| `CI_MobCooldownMin` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:69 | eklentinin kendi adı | - |
| `CI_SpawnDistance` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:66 | eklentinin kendi adı | - |
| `CI_SpawnDistanceClose` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:67 | eklentinin kendi adı | - |
| `CollisionDecal` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:19 | doğrulandı | entities/obj_vj_combineball.lua:30 |
| `ConfigureNodeTable` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:230 | eklentinin kendi adı | - |
| `ConstantlyFaceEnemy` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:612 | doğrulandı | entities/npc_vj_creature_base/init.lua:143 |
| `ConstantlyFaceEnemy_IfVisible` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:613 | doğrulandı | entities/npc_vj_creature_base/init.lua:144 |
| `ConstantlyFaceEnemy_MinDistance` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:615 | doğrulandı | entities/npc_vj_creature_base/init.lua:147 |
| `ConstantlyFaceEnemy_Postures` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:614 | doğrulandı | entities/npc_vj_creature_base/init.lua:146 |
| `Contact` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/shared.lua:5 | doğrulandı | entities/npc_vj_creature_base/shared.lua:5 |
| `ControllerParams` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:17 | doğrulandı | entities/npc_vj_creature_base/init.lua:28 |
| `corpse` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:104 | doğrulandı | autorun/vj_base_autorun.lua:68 |
| `CreateCombatForm` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:270 | eklentinin kendi adı | - |
| `CreateGibEntity` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:110 | doğrulandı | vj_base/ai/core.lua:295 |
| `CreateMuffins` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:355 | eklentinin kendi adı | - |
| `CurrentBreathSound` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_egg/init.lua:111 | doğrulandı | entities/npc_vj_creature_base/init.lua:1884 |
| `CurrentSound` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_egg/init.lua:85 | eklentinin kendi adı | - |
| `CustomOnRemove` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_egg/init.lua:146 | doğrulandı | entities/npc_vj_creature_base/init.lua:934 |
| `CustomOnThink_Muffins` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:448 | eklentinin kendi adı | - |
| `Dead` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:515 | doğrulandı | entities/obj_vj_projectile_base/init.lua:100 |
| `DeathAnimationChance` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:62 | doğrulandı | entities/npc_vj_creature_base/init.lua:225 |
| `DeathAnimEffects` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:71 | eklentinin kendi adı | - |
| `DeathDelayTime` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_egg/init.lua:18 | doğrulandı | entities/npc_vj_creature_base/init.lua:214 |
| `DeathEffects` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle_dead/init.lua:45 | doğrulandı | entities/obj_vj_projectile_base/init.lua:174 |
| `DeathSoundLevel` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:72 | doğrulandı | entities/npc_vj_creature_base/init.lua:505 |
| `Default` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:77 | doğrulandı | entities/obj_vj_gib/init.lua:10 |
| `DeleteOnRemove` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:375 | doğrulandı | entities/npc_vj_tank_base/init.lua:240 |
| `DieTime` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:54 | doğrulandı | effects/VJ_Tracer_Red/init.lua:28 |
| `Dir` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:31 | doğrulandı | effects/VJ_Tracer_Red/init.lua:26 |
| `DirectDamage` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_thorn/init.lua:16 | doğrulandı | entities/obj_vj_combineball.lua:31 |
| `DirectDamageType` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_thorn/init.lua:17 | doğrulandı | entities/obj_vj_combineball.lua:32 |
| `DisableChasingEnemy` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:239 | doğrulandı | entities/npc_vj_creature_base/init.lua:92 |
| `DisableDefaultMeleeAttackDamageCode` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:39 | doğrulandı | entities/npc_vj_creature_base/init.lua:253 |
| `Disposition` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:469 | doğrulandı | entities/npc_vj_creature_base/init.lua:1953 |
| `DoBoneAttach` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle_dead/init.lua:50 | eklentinin kendi adı | - |
| `DoesDirectDamage` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_thorn/init.lua:15 | doğrulandı | entities/obj_vj_crossbowbolt.lua:25 |
| `DoesRadiusDamage` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:14 | doğrulandı | entities/obj_vj_grenade.lua:28 |
| `DoMusic` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/cl_init.lua:21 | eklentinin kendi adı | - |
| `Draw` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/cl_init.lua:9 | doğrulandı | entities/npc_vj_creature_base/shared.lua:66 |
| `DrawShadow` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:810 | doğrulandı | entities/npc_vj_creature_base/init.lua:1064 |
| `DrawTranslucent` | ENT/SWEP/self alanı-fonksiyonu | entities/prop_vj_flood_youdied/shared.lua:22 | doğrulandı | entities/npc_vj_creature_base/shared.lua:67 |
| `DropToFloor` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:682 | doğrulandı | autorun/vj_controls.lua:146 |
| `DynamicLightBrightness` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:114 | eklentinin kendi adı | - |
| `DynamicLightColor` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:110 | eklentinin kendi adı | - |
| `DynamicLightSize` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:116 | eklentinin kendi adı | - |
| `EffectBlend` | ENT/SWEP/self alanı-fonksiyonu | entities/vj_halo_effect_manager/cl_init.lua:11 | eklentinin kendi adı | - |
| `EmitSound` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:96 | doğrulandı | autorun/vj_base_autorun.lua:297 |
| `EndPos` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:19 | doğrulandı | effects/VJ_Tracer_Red/init.lua:13 |
| `Enhanced` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:133 | eklentinin kendi adı | - |
| `EnhanceFlood` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:257 | eklentinin kendi adı | - |
| `EntIndex` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:480 | doğrulandı | entities/npc_vj_creature_base/init.lua:1828 |
| `EntitiesToNoCollide` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:11 | doğrulandı | entities/npc_vj_creature_base/init.lua:26 |
| `EntitiesToSpawn` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_randcombat/init.lua:20 | doğrulandı | entities/obj_vj_spawner_base/init.lua:15 |
| `Entity` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_thorn/cl_init.lua:10 | doğrulandı | autorun/vj_base_autorun.lua:226 |
| `ExecuteMeleeAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:114 | doğrulandı | entities/npc_vj_creature_base/init.lua:2449 |
| `ExecuteRangeAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_mortar/init.lua:92 | doğrulandı | entities/npc_vj_creature_base/init.lua:2623 |
| `Explode` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:67 | doğrulandı | entities/obj_vj_spawner_base/init.lua:81 |
| `FindClearArea` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:189 | eklentinin kendi adı | - |
| `FindMortarSpot` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:169 | eklentinin kendi adı | - |
| `FindSurvivors` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:128 | eklentinin kendi adı | - |
| `FireNeedle` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:235 | eklentinin kendi adı | - |
| `Flinching` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:515 | doğrulandı | vj_base/ai/core.lua:162 |
| `Flood_Pure` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:124 | eklentinin kendi adı | - |
| `FloodClasses` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:5 | eklentinin kendi adı | - |
| `FloodControl` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:192 | eklentinin kendi adı | - |
| `FloodFollowBone` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:156 | eklentinin kendi adı | - |
| `FloodInit` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:141 | eklentinin kendi adı | - |
| `FloodKnockback` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:27 | eklentinin kendi adı | - |
| `FloodLeapVelocityForward` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:48 | eklentinin kendi adı | - |
| `FloodLeapVelocityUp` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:49 | eklentinin kendi adı | - |
| `FloodThink` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:633 | eklentinin kendi adı | - |
| `FootstepSoundLevel` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:232 | doğrulandı | entities/npc_vj_creature_base/init.lua:472 |
| `FootstepSoundPitch` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:232 | doğrulandı | entities/npc_vj_creature_base/init.lua:511 |
| `FootstepSoundTimerRun` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:39 | doğrulandı | entities/npc_vj_creature_base/init.lua:339 |
| `FootstepSoundTimerWalk` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:40 | doğrulandı | entities/npc_vj_creature_base/init.lua:338 |
| `ForceMeleeAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:514 | eklentinin kendi adı | - |
| `FrontMat` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_tracer/init.lua:85 | eklentinin kendi adı | - |
| `GetActiveWeapon` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:164 | doğrulandı | entities/npc_vj_creature_base/init.lua:982 |
| `GetActivity` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:189 | doğrulandı | entities/npc_vj_human_base/init.lua:3763 |
| `GetAngles` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:527 | doğrulandı | entities/npc_vj_creature_base/init.lua:2762 |
| `GetAttachment` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_mortar/init.lua:56 | doğrulandı | effects/VJ_MuzzleFlash_Player/init.lua:14 |
| `GetAttackTimer` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:544 | doğrulandı | vj_base/ai/core.lua:972 |
| `GetBoneCount` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:103 | GMod motoru | Entity:GetBoneCount |
| `GetBonePosition` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:104 | doğrulandı | entities/npc_vj_creature_base/init.lua:3434 |
| `GetClass` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:763 | doğrulandı | entities/npc_vj_creature_base/init.lua:1573 |
| `GetCreator` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:139 | doğrulandı | entities/npc_vj_creature_base/init.lua:1627 |
| `GetEffectedEntity` | ENT/SWEP/self alanı-fonksiyonu | entities/vj_halo_effect_manager/init.lua:32 | eklentinin kendi adı | - |
| `GetEnemy` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:193 | doğrulandı | entities/npc_vj_creature_base/init.lua:711 |
| `GetForward` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:72 | doğrulandı | effects/VJ_VehicleExhaust/init.lua:16 |
| `GetManipulateBoneScale` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:187 | GMod motoru | Entity:GetManipulateBoneScale |
| `GetMaxHealth` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:149 | doğrulandı | entities/npc_vj_creature_base/init.lua:2016 |
| `GetNetworkedEntity` | ENT/SWEP/self alanı-fonksiyonu | entities/vj_halo_effect_manager/cl_init.lua:22 | GMod motoru | Entity:GetNetworkedEntity |
| `GetNetworkedInt` | ENT/SWEP/self alanı-fonksiyonu | entities/vj_halo_effect_manager/cl_init.lua:19 | GMod motoru | Entity:GetNetworkedInt |
| `GetNetworkedString` | ENT/SWEP/self alanı-fonksiyonu | entities/vj_halo_effect_manager/cl_init.lua:21 | GMod motoru | Entity:GetNetworkedString |
| `GetOwner` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle/init.lua:82 | doğrulandı | effects/VJ_MuzzleFlash_Player/init.lua:9 |
| `GetPhysicsObject` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:31 | doğrulandı | entities/npc_vj_creature_base/init.lua:802 |
| `GetPos` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:526 | doğrulandı | entities/npc_vj_creature_base/init.lua:711 |
| `GetRight` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:137 | doğrulandı | entities/npc_vj_creature_base/init.lua:1402 |
| `GetSoundPitch` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:232 | doğrulandı | vj_base/ai/core.lua:940 |
| `GetState` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:516 | doğrulandı | vj_base/ai/core.lua:930 |
| `GetUp` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:72 | doğrulandı | entities/npc_vj_creature_base/init.lua:720 |
| `GibOnDeathFilter` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:63 | doğrulandı | entities/npc_vj_creature_base/init.lua:239 |
| `Give` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:165 | doğrulandı | entities/npc_vj_human_base/init.lua:2249 |
| `GraveMind` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:63 | eklentinin kendi adı | - |
| `GravemindSpeak` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:172 | eklentinin kendi adı | - |
| `HandleGibOnDeath` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:76 | doğrulandı | entities/npc_vj_creature_base/init.lua:917 |
| `HasCamo` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:141 | eklentinin kendi adı | - |
| `HasDeathAnimation` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:60 | doğrulandı | entities/npc_vj_creature_base/init.lua:222 |
| `HasDeathCorpse` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:38 | doğrulandı | entities/npc_vj_creature_base/init.lua:228 |
| `HasExtraMeleeAttackSounds` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:42 | doğrulandı | entities/npc_vj_creature_base/init.lua:371 |
| `HasFootstepSounds` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:37 | doğrulandı | entities/npc_vj_creature_base/init.lua:336 |
| `HasIdleAnimation` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_needler/shared.lua:55 | doğrulandı | weapons/weapon_vj_base/shared.lua:98 |
| `HasLeapAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:40 | doğrulandı | entities/npc_vj_creature_base/init.lua:309 |
| `HasMeleeAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:33 | doğrulandı | entities/npc_vj_creature_base/init.lua:249 |
| `HasMeleeAttackKnockBack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:26 | doğrulandı | entities/npc_vj_creature_base/init.lua:252 |
| `HasPoseParameterLooking` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:586 | doğrulandı | entities/npc_vj_creature_base/init.lua:149 |
| `HasRangeAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_mortar/init.lua:28 | doğrulandı | entities/npc_vj_creature_base/init.lua:289 |
| `HasShield` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:138 | eklentinin kendi adı | - |
| `Health` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:149 | doğrulandı | autorun/vj_base_autorun.lua:102 |
| `HoldType` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:13 | doğrulandı | weapons/weapon_vj_357.lua:16 |
| `HullType` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:10 | doğrulandı | entities/npc_vj_creature_base/init.lua:25 |
| `HumanSounds` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:130 | eklentinin kendi adı | - |
| `IdleSoundLevel` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:67 | doğrulandı | entities/npc_vj_creature_base/init.lua:474 |
| `IdleSoundPitch` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:24 | doğrulandı | entities/npc_vj_creature_base/init.lua:513 |
| `Immune_Dissolve` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:33 | doğrulandı | entities/npc_vj_creature_base/init.lua:191 |
| `Immune_Sonic` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:34 | doğrulandı | entities/npc_vj_creature_base/init.lua:195 |
| `Immune_Toxic` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:32 | doğrulandı | entities/npc_vj_creature_base/init.lua:192 |
| `InfectableHL2Models` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:464 | eklentinin kendi adı | - |
| `InfectionAI` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:220 | eklentinin kendi adı | - |
| `Information` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/shared.lua:6 | doğrulandı | entities/npc_vj_test_aerial/shared.lua:6 |
| `Init` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:65 | doğrulandı | entities/npc_vj_creature_base/init.lua:555 |
| `Initialize` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle_dead/init.lua:8 | doğrulandı | entities/npc_vj_creature_base/init.lua:1550 |
| `InitPhys` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:30 | doğrulandı | entities/obj_vj_combineball.lua:38 |
| `Instructions` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/shared.lua:7 | doğrulandı | weapons/weapon_vj_base/shared.lua:15 |
| `IsAbleToMeleeAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:515 | doğrulandı | vj_base/ai/core.lua:156 |
| `IsActivated` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:65 | eklentinin kendi adı | - |
| `IsBehindMe` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:558 | eklentinin kendi adı | - |
| `IsBlocking` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_tank/init.lua:230 | eklentinin kendi adı | - |
| `IsHalo3Infection` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:101 | eklentinin kendi adı | - |
| `IsHalo3Projectile` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:28 | eklentinin kendi adı | - |
| `IsLatched` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:105 | eklentinin kendi adı | - |
| `IsOnGround` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:189 | doğrulandı | entities/npc_vj_creature_base/init.lua:2300 |
| `IsUnreachable` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:620 | doğrulandı | entities/npc_vj_creature_base/init.lua:1779 |
| `IsUsingCamo` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:145 | eklentinin kendi adı | - |
| `IsValid` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:529 | doğrulandı | effects/VJ_MuzzleFlash_Player/init.lua:8 |
| `JumpParams` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:26 | doğrulandı | entities/npc_vj_creature_base/init.lua:54 |
| `Latch` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:138 | eklentinin kendi adı | - |
| `LatchAI` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:160 | eklentinin kendi adı | - |
| `LatchBone` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:107 | eklentinin kendi adı | - |
| `LatchedEnt` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:106 | eklentinin kendi adı | - |
| `LatchT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:108 | eklentinin kendi adı | - |
| `LeapAttackAnimationFaceEnemy` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:42 | doğrulandı | entities/npc_vj_creature_base/init.lua:315 |
| `LeapAttackDamage` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:50 | doğrulandı | entities/npc_vj_creature_base/init.lua:310 |
| `LeapAttackDamageDistance` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:51 | doğrulandı | entities/npc_vj_creature_base/init.lua:320 |
| `LeapAttackExtraTimers` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:32 | doğrulandı | entities/npc_vj_creature_base/init.lua:328 |
| `LeapAttackMaxDistance` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:43 | doğrulandı | entities/npc_vj_creature_base/init.lua:319 |
| `LeapAttackMinDistance` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:44 | doğrulandı | entities/npc_vj_creature_base/init.lua:318 |
| `Length` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:36 | doğrulandı | entities/npc_vj_creature_base/init.lua:1867 |
| `LocalToWorld` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:335 | doğrulandı | entities/npc_vj_tankg_base/init.lua:270 |
| `LookupAttachment` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:224 | doğrulandı | entities/npc_vj_creature_base/init.lua:796 |
| `LookupSequence` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:160 | doğrulandı | vj_base/ai/core.lua:679 |
| `MadeForNPCsOnly` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:11 | doğrulandı | weapons/weapon_vj_base/shared.lua:19 |
| `MainMat` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:126 | eklentinin kendi adı | - |
| `MaintainActivity` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:92 | doğrulandı | vj_base/ai/schedules.lua:163 |
| `MaintainAlertBehavior` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:547 | doğrulandı | entities/npc_vj_creature_base/init.lua:1744 |
| `ManageAI` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:111 | eklentinin kendi adı | - |
| `ManageVars` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:110 | eklentinin kendi adı | - |
| `ManipulateBoneAngles` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:339 | GMod motoru | Entity:ManipulateBoneAngles |
| `ManipulateBoneJiggle` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:102 | GMod motoru | Entity:ManipulateBoneJiggle |
| `ManipulateBonePosition` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:349 | GMod motoru | Entity:ManipulateBonePosition |
| `ManipulateBoneScale` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:187 | doğrulandı | entities/obj_vj_controller/shared.lua:70 |
| `MaxAmmo` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:169 | eklentinin kendi adı | - |
| `MaxLeaveDistance` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_squad_a/init.lua:8 | eklentinin kendi adı | - |
| `MeleeAttack_IsPropAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:529 | doğrulandı | vj_base/ai/core.lua:157 |
| `MeleeAttackAngleRadius` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:644 | doğrulandı | entities/npc_vj_creature_base/init.lua:260 |
| `MeleeAttackAnimationDecreaseLengthAmount` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:536 | doğrulandı | entities/npc_vj_creature_base/init.lua:257 |
| `MeleeAttackAnimationFaceEnemy` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:12 | doğrulandı | entities/npc_vj_creature_base/init.lua:256 |
| `MeleeAttackDamage` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:112 | doğrulandı | entities/npc_vj_creature_base/init.lua:250 |
| `MeleeAttackDamageAngleRadius` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:629 | doğrulandı | entities/npc_vj_creature_base/init.lua:262 |
| `MeleeAttackDamageDistance` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:113 | doğrulandı | entities/npc_vj_creature_base/init.lua:261 |
| `MeleeAttackDamageType` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:23 | doğrulandı | entities/npc_vj_creature_base/init.lua:251 |
| `MeleeAttackDistance` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:35 | doğrulandı | entities/npc_vj_creature_base/init.lua:259 |
| `MeleeAttackKnockbackVelocity` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:83 | doğrulandı | entities/npc_vj_creature_base/init.lua:719 |
| `MeleeAttackSoundLevel` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:71 | doğrulandı | entities/npc_vj_creature_base/init.lua:490 |
| `MobSpawnRate` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:46 | eklentinin kendi adı | - |
| `Model` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:8 | doğrulandı | entities/npc_vj_creature_base/init.lua:14 |
| `MortarPositions` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:157 | eklentinin kendi adı | - |
| `MoveInGroup` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_squad_base/init.lua:36 | eklentinin kendi adı | - |
| `MovementType` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:218 | doğrulandı | entities/npc_vj_creature_base/init.lua:45 |
| `MuffinFollowCode` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:479 | eklentinin kendi adı | - |
| `MuffinInfection` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:456 | eklentinin kendi adı | - |
| `Next` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:195 | eklentinin kendi adı | - |
| `NextAICheckTime` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:76 | eklentinin kendi adı | - |
| `NextAlertSoundT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:528 | doğrulandı | vj_base/ai/core.lua:179 |
| `NextAllyKilledT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:80 | eklentinin kendi adı | - |
| `NextAnyAttackTime_Leap` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:47 | doğrulandı | entities/npc_vj_creature_base/init.lua:326 |
| `NextAnyAttackTime_Melee` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:544 | doğrulandı | entities/npc_vj_creature_base/init.lua:266 |
| `NextAttemptToSpawnT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:136 | eklentinin kendi adı | - |
| `NextCamoT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:144 | eklentinin kendi adı | - |
| `NextCanWalkT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:137 | eklentinin kendi adı | - |
| `NextEffectBlendT` | ENT/SWEP/self alanı-fonksiyonu | entities/vj_halo_effect_manager/cl_init.lua:10 | eklentinin kendi adı | - |
| `NextEnhanceCheckT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:135 | eklentinin kendi adı | - |
| `NextInfectedSpawnTime` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:77 | eklentinin kendi adı | - |
| `NextInfectionThinkT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:103 | eklentinin kendi adı | - |
| `NextLeapAttackTime` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:46 | doğrulandı | entities/npc_vj_creature_base/init.lua:325 |
| `NextLMB` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:215 | eklentinin kendi adı | - |
| `NextMeleeAttackTime` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:550 | doğrulandı | entities/npc_vj_creature_base/init.lua:265 |
| `NextMobSpawnTime` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:78 | eklentinin kendi adı | - |
| `NextNeedleAttackT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:116 | eklentinin kendi adı | - |
| `NextRegen` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:146 | eklentinin kendi adı | - |
| `NextRMB` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:217 | eklentinin kendi adı | - |
| `NextSlitherT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:134 | eklentinin kendi adı | - |
| `NextSpitT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_tank/init.lua:232 | eklentinin kendi adı | - |
| `NextThink` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:193 | doğrulandı | entities/npc_vj_creature_base/init.lua:2409 |
| `NextTransformT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:118 | eklentinin kendi adı | - |
| `NextWepCheckT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:569 | eklentinin kendi adı | - |
| `NoFloodDetected` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:198 | eklentinin kendi adı | - |
| `NoNodes` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:52 | eklentinin kendi adı | - |
| `Normal` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:34 | doğrulandı | vj_base/menu/spawn.lua:319 |
| `Not_Finished` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:79 | eklentinin kendi adı | - |
| `NPC_CustomSpread` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:16 | doğrulandı | weapons/weapon_vj_357.lua:23 |
| `NPC_ExtraFireSound` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_rpg/shared.lua:23 | doğrulandı | weapons/weapon_vj_base/shared.lua:60 |
| `NPC_NextPrimaryFire` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:15 | doğrulandı | weapons/weapon_vj_357.lua:22 |
| `NPC_ReloadSound` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_plasma/shared.lua:29 | doğrulandı | weapons/weapon_vj_ar2.lua:30 |
| `NPC_TimeUntilFire` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:17 | doğrulandı | weapons/weapon_vj_ar2.lua:28 |
| `NPC_TimeUntilFireExtraTimers` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:18 | doğrulandı | weapons/weapon_vj_ar2.lua:29 |
| `OBBCenter` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:72 | doğrulandı | entities/npc_vj_creature_base/init.lua:1441 |
| `OBBMaxs` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:580 | doğrulandı | entities/npc_vj_creature_base/init.lua:2114 |
| `OBBMins` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:579 | doğrulandı | entities/npc_vj_creature_base/init.lua:2114 |
| `OnBleed` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:83 | doğrulandı | entities/npc_vj_creature_base/init.lua:873 |
| `OnCreateDeathCorpse` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:748 | doğrulandı | entities/npc_vj_creature_base/init.lua:932 |
| `OnDamaged` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:164 | doğrulandı | entities/npc_vj_creature_base/init.lua:871 |
| `OnDealDamage` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:70 | doğrulandı | entities/obj_vj_projectile_base/init.lua:88 |
| `OnDeath` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_egg/init.lua:115 | doğrulandı | entities/npc_vj_creature_base/init.lua:930 |
| `OnDestroy` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:88 | doğrulandı | entities/obj_vj_combineball.lua:161 |
| `OnInput` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:227 | doğrulandı | entities/npc_vj_test_interactive/init.lua:24 |
| `OnLeapAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:70 | doğrulandı | entities/npc_vj_creature_base/init.lua:831 |
| `OnLeapAttackExecute` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:328 | doğrulandı | entities/npc_vj_creature_base/init.lua:854 |
| `OnMeleeAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:519 | doğrulandı | entities/npc_vj_creature_base/init.lua:708 |
| `OnPrimaryAttack` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_needler/shared.lua:58 | doğrulandı | weapons/weapon_vj_base/shared.lua:215 |
| `OnRemove` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_thorn/cl_init.lua:13 | doğrulandı | entities/obj_vj_controller/init.lua:608 |
| `OnThink` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:171 | doğrulandı | entities/npc_vj_creature_base/init.lua:563 |
| `OnTransformed` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:157 | eklentinin kendi adı | - |
| `Owner` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_needler/shared.lua:64 | GMod motoru | SWEP.Owner (Weapon:GetOwner) |
| `ParentsEnemy` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:60 | eklentinin kendi adı | - |
| `PauseAttacks` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:515 | doğrulandı | vj_base/ai/core.lua:143 |
| `PickRandomSurvivor` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:232 | eklentinin kendi adı | - |
| `PlayAnim` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:555 | doğrulandı | vj_base/ai/core.lua:631 |
| `PlaySoundSystem` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:531 | doğrulandı | vj_base/ai/core.lua:2944 |
| `previousNodes` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:45 | eklentinin kendi adı | - |
| `Primary` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:24 | doğrulandı | entities/npc_vj_human_base/init.lua:2243 |
| `PrimaryEffects_DynamicLightColor` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_plasma/shared.lua:34 | doğrulandı | weapons/weapon_vj_ar2.lua:42 |
| `PrimaryEffects_MuzzleAttachment` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:30 | doğrulandı | weapons/weapon_vj_357.lua:35 |
| `PrimaryEffects_MuzzleFlash` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_needler/shared.lua:45 | doğrulandı | weapons/weapon_vj_base/shared.lua:152 |
| `PrimaryEffects_ShellType` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_shotgun/shared.lua:30 | doğrulandı | weapons/weapon_vj_9mmpistol.lua:34 |
| `PrimaryEffects_SpawnDynamicLight` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_needler/shared.lua:46 | doğrulandı | weapons/weapon_vj_base/shared.lua:159 |
| `PrimaryEffects_SpawnShells` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:31 | doğrulandı | weapons/weapon_vj_357.lua:36 |
| `PrintName` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/shared.lua:3 | doğrulandı | entities/npc_vj_creature_base/shared.lua:3 |
| `PropInteraction` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:36 | doğrulandı | entities/npc_vj_creature_base/init.lua:166 |
| `PureType` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:76 | eklentinin kendi adı | - |
| `Purpose` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/shared.lua:6 | doğrulandı | weapons/weapon_vj_base/shared.lua:14 |
| `RadiusDamage` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:16 | doğrulandı | entities/obj_vj_grenade.lua:30 |
| `RadiusDamageRadius` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:15 | doğrulandı | entities/obj_vj_grenade.lua:29 |
| `RadiusDamageType` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:18 | doğrulandı | entities/obj_vj_grenade.lua:32 |
| `RadiusDamageUseRealisticRadius` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:17 | doğrulandı | entities/obj_vj_grenade.lua:31 |
| `RandomSpitChance` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_tank/init.lua:12 | eklentinin kendi adı | - |
| `RangeAttackAngleRadius` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_mortar/init.lua:34 | doğrulandı | entities/npc_vj_creature_base/init.lua:299 |
| `RangeAttackMaxDistance` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_mortar/init.lua:31 | doğrulandı | entities/npc_vj_creature_base/init.lua:298 |
| `RangeAttackMinDistance` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_mortar/init.lua:32 | doğrulandı | entities/npc_vj_creature_base/init.lua:297 |
| `RangeAttackProjectiles` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_mortar/init.lua:29 | doğrulandı | entities/npc_vj_creature_base/init.lua:290 |
| `RangeAttackProjPos` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_mortar/init.lua:55 | doğrulandı | entities/npc_vj_creature_base/init.lua:795 |
| `RangeAttackProjVel` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_mortar/init.lua:59 | doğrulandı | entities/npc_vj_creature_base/init.lua:800 |
| `RegenerateHealth` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:147 | eklentinin kendi adı | - |
| `Reload_TimeUntilAmmoIsSet` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_needler/shared.lua:52 | doğrulandı | weapons/weapon_vj_357.lua:39 |
| `Remove` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:161 | doğrulandı | entities/npc_vj_creature_base/init.lua:2100 |
| `Removed` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle_dead/init.lua:40 | doğrulandı | vj_base/convars.lua:175 |
| `RemoveFlags` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:826 | doğrulandı | entities/npc_vj_creature_base/init.lua:1676 |
| `RemoveTime` | ENT/SWEP/self alanı-fonksiyonu | entities/prop_vj_flood_youdied/init.lua:19 | eklentinin kendi adı | - |
| `ResetSequence` | ENT/SWEP/self alanı-fonksiyonu | entities/prop_vj_flood_youdied/init.lua:17 | doğrulandı | entities/obj_vj_combineball.lua:57 |
| `ResetWalkT` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:138 | eklentinin kendi adı | - |
| `SCHEDULE_GOTO_POSITION` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:726 | doğrulandı | vj_base/ai/schedules.lua:23 |
| `SequenceDuration` | ENT/SWEP/self alanı-fonksiyonu | entities/prop_vj_flood_youdied/init.lua:16 | doğrulandı | vj_base/ai/core.lua:556 |
| `SetAngles` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:538 | doğrulandı | entities/npc_vj_creature_base/init.lua:2638 |
| `SetBodygroup` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_egg/init.lua:117 | doğrulandı | entities/npc_vj_creature_base/init.lua:3367 |
| `SetCollisionBounds` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:126 | doğrulandı | entities/npc_vj_tank_base/init.lua:174 |
| `SetCollisionGroup` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:465 | doğrulandı | entities/npc_vj_creature_base/init.lua:1567 |
| `SetColor` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle/init.lua:29 | doğrulandı | effects/VJ_Blood1/init.lua:13 |
| `SetEffectedEntity` | ENT/SWEP/self alanı-fonksiyonu | entities/vj_halo_effect_manager/init.lua:28 | eklentinin kendi adı | - |
| `SetEffectTime` | ENT/SWEP/self alanı-fonksiyonu | entities/vj_halo_effect_manager/init.lua:23 | eklentinin kendi adı | - |
| `SetEffectType` | ENT/SWEP/self alanı-fonksiyonu | entities/vj_halo_effect_manager/init.lua:36 | eklentinin kendi adı | - |
| `SetGroundEntity` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:85 | doğrulandı | entities/npc_vj_creature_base/init.lua:1685 |
| `SetHealth` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:151 | doğrulandı | entities/npc_vj_creature_base/init.lua:1602 |
| `SetLastPosition` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:725 | doğrulandı | entities/npc_vj_creature_base/init.lua:2083 |
| `SetLayerPlaybackRate` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:347 | doğrulandı | vj_base/ai/core.lua:771 |
| `SetLayerPriority` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:346 | doğrulandı | vj_base/ai/core.lua:769 |
| `SetMaterial` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:808 | doğrulandı | effects/VJ_Tracer_Red/init.lua:52 |
| `SetModel` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle_dead/init.lua:9 | doğrulandı | entities/npc_vj_creature_base/init.lua:1561 |
| `SetModelScale` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:81 | doğrulandı | entities/obj_vj_flareround.lua:40 |
| `SetMoveType` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:161 | doğrulandı | entities/npc_vj_creature_base/init.lua:1679 |
| `SetNetworkedEntity` | ENT/SWEP/self alanı-fonksiyonu | entities/vj_halo_effect_manager/init.lua:29 | GMod motoru | Entity:SetNetworkedEntity |
| `SetNetworkedInt` | ENT/SWEP/self alanı-fonksiyonu | entities/vj_halo_effect_manager/init.lua:24 | GMod motoru | Entity:SetNetworkedInt |
| `SetNetworkedString` | ENT/SWEP/self alanı-fonksiyonu | entities/vj_halo_effect_manager/init.lua:37 | GMod motoru | Entity:SetNetworkedString |
| `SetNoDraw` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:169 | doğrulandı | entities/obj_vj_controller/init.lua:85 |
| `SetNotSolid` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:162 | doğrulandı | entities/obj_vj_spawner_base/init.lua:198 |
| `SetNWBool` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:258 | GMod motoru | Entity:SetNWBool |
| `SetNWFloat` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:137 | GMod motoru | Entity:SetNWFloat |
| `SetOwner` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:466 | doğrulandı | entities/npc_vj_creature_base/init.lua:2640 |
| `SetPhysicsDamageScale` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:132 | doğrulandı | vj_base/ai/core.lua:1384 |
| `SetPlaybackRate` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:177 | doğrulandı | vj_base/funcs.lua:874 |
| `SetPos` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:537 | doğrulandı | autorun/vj_base_autorun.lua:246 |
| `SetPoseParameter` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:588 | doğrulandı | entities/npc_vj_creature_base/init.lua:977 |
| `SetRenderBoundsWS` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:32 | doğrulandı | effects/VJ_Tracer_Red/init.lua:25 |
| `SetSkin` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:175 | doğrulandı | entities/npc_vj_creature_base/init.lua:1409 |
| `SetSolid` | ENT/SWEP/self alanı-fonksiyonu | entities/prop_vj_flood_youdied/init.lua:14 | doğrulandı | entities/npc_vj_creature_base/init.lua:1566 |
| `SetVelocity` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:90 | doğrulandı | effects/VJ_Blood1/init.lua:32 |
| `ShieldHealth` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat_elite/init.lua:139 | eklentinin kendi adı | - |
| `ShootPosFlood` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:343 | eklentinin kendi adı | - |
| `SightAngle` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:10 | doğrulandı | entities/npc_vj_creature_base/init.lua:41 |
| `Slot` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_needler/shared.lua:12 | doğrulandı | weapons/weapon_vj_357.lua:17 |
| `SlotPos` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_needler/shared.lua:13 | doğrulandı | weapons/weapon_vj_357.lua:18 |
| `SoundTbl_Alert` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:208 | doğrulandı | entities/npc_vj_creature_base/init.lua:405 |
| `SoundTbl_AllyDeath` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:289 | doğrulandı | entities/npc_vj_creature_base/init.lua:420 |
| `SoundTbl_Assimilation` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:77 | eklentinin kendi adı | - |
| `SoundTbl_BeforeMeleeAttack` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:55 | doğrulandı | entities/npc_vj_creature_base/init.lua:408 |
| `SoundTbl_Breath` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_egg/init.lua:58 | doğrulandı | entities/npc_vj_creature_base/init.lua:390 |
| `SoundTbl_CallForHelp` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:271 | doğrulandı | entities/npc_vj_creature_base/init.lua:406 |
| `SoundTbl_CombatIdle` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:232 | doğrulandı | entities/npc_vj_creature_base/init.lua:394 |
| `SoundTbl_Death` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:57 | doğrulandı | entities/npc_vj_creature_base/init.lua:424 |
| `SoundTbl_FootStep` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:54 | doğrulandı | entities/npc_vj_creature_base/init.lua:389 |
| `SoundTbl_Idle` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:129 | doğrulandı | entities/npc_vj_creature_base/init.lua:391 |
| `SoundTbl_Impact` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:58 | doğrulandı | entities/npc_vj_creature_base/init.lua:422 |
| `SoundTbl_KilledEnemy` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:277 | doğrulandı | entities/npc_vj_creature_base/init.lua:419 |
| `SoundTbl_LeapAttackDamage` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:48 | doğrulandı | entities/npc_vj_creature_base/init.lua:417 |
| `SoundTbl_MeleeAttackExtra` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_tank/init.lua:58 | doğrulandı | entities/npc_vj_creature_base/init.lua:410 |
| `SoundTbl_MeleeAttackMiss` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:64 | doğrulandı | entities/npc_vj_creature_base/init.lua:411 |
| `SoundTbl_OnCollide` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/init.lua:21 | doğrulandı | entities/obj_vj_combineball.lua:34 |
| `SoundTbl_Pain` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:56 | doğrulandı | entities/npc_vj_creature_base/init.lua:421 |
| `SoundTbl_SackIdle` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_egg/init.lua:24 | eklentinin kendi adı | - |
| `SoundTbl_Spew` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_tank/init.lua:53 | eklentinin kendi adı | - |
| `SoundTbl_Thud` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:150 | eklentinin kendi adı | - |
| `Spawnable` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_flood_mortar/shared.lua:9 | doğrulandı | entities/obj_vj_flareround.lua:15 |
| `SpawnableFlood` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:147 | eklentinin kendi adı | - |
| `SpawnableNPCs` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:73 | eklentinin kendi adı | - |
| `SpawnableWeapons` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:165 | eklentinin kendi adı | - |
| `SpawnedFlood` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:146 | eklentinin kendi adı | - |
| `SpawnFlood` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:79 | eklentinin kendi adı | - |
| `SpawnFunction` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_egg/init.lua:73 | eklentinin kendi adı | - |
| `SpawnInfected` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:189 | eklentinin kendi adı | - |
| `SpawnPosition` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:156 | doğrulandı | entities/obj_vj_spawner_base/init.lua:27 |
| `SpawnWithWeapons` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:133 | eklentinin kendi adı | - |
| `Speed` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:36 | doğrulandı | entities/npc_vj_tank_base/init.lua:338 |
| `Squad` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_squad_base/init.lua:14 | eklentinin kendi adı | - |
| `StartAng` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle_dead/init.lua:39 | eklentinin kendi adı | - |
| `StartBone` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle_dead/init.lua:59 | eklentinin kendi adı | - |
| `StartEngineTask` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:91 | doğrulandı | vj_base/ai/schedules.lua:549 |
| `StartHealth` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:9 | doğrulandı | entities/npc_vj_creature_base/init.lua:17 |
| `StartLight1` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle/init.lua:45 | eklentinin kendi adı | - |
| `StartPos` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:18 | doğrulandı | effects/VJ_Tracer_Red/init.lua:12 |
| `StartTime` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:35 | eklentinin kendi adı | - |
| `StopAttacks` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:546 | doğrulandı | entities/npc_vj_creature_base/init.lua:2730 |
| `StopParticles` | ENT/SWEP/self alanı-fonksiyonu | entities/prop_vj_flood_youdied/init.lua:73 | doğrulandı | entities/obj_vj_flareround.lua:134 |
| `TakeDamage` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:336 | doğrulandı | entities/npc_vj_creature_base/init.lua:2099 |
| `tbl_Muffins` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:490 | eklentinin kendi adı | - |
| `tbl_NPCsWithEnemies` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:75 | eklentinin kendi adı | - |
| `tbl_SpawnedNPCs` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_director/init.lua:74 | eklentinin kendi adı | - |
| `tbl_SquadSpawn` | ENT/SWEP/self alanı-fonksiyonu | entities/sent_vj_flood_squad_a/init.lua:9 | eklentinin kendi adı | - |
| `Think` | ENT/SWEP/self alanı-fonksiyonu | entities/obj_vj_halo_needle_dead/init.lua:63 | doğrulandı | entities/npc_vj_creature_base/init.lua:1861 |
| `TimeUntilLeapAttackDamage` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:45 | doğrulandı | entities/npc_vj_creature_base/init.lua:323 |
| `TimeUntilMeleeAttackDamage` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:22 | doğrulandı | entities/npc_vj_creature_base/init.lua:264 |
| `TimeUntilRangeAttackProjectileRelease` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_mortar/init.lua:33 | doğrulandı | entities/npc_vj_creature_base/init.lua:301 |
| `TracerColor` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:133 | eklentinin kendi adı | - |
| `TracerTime` | ENT/SWEP/self alanı-fonksiyonu | effects/vj_haloce_plasma/init.lua:36 | doğrulandı | effects/VJ_Tracer_Red/init.lua:27 |
| `Transform` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_ranged/init.lua:179 | eklentinin kendi adı | - |
| `Transforming` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_tank/init.lua:231 | eklentinin kendi adı | - |
| `Type` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/shared.lua:2 | doğrulandı | entities/npc_vj_creature_base/shared.lua:2 |
| `Unlatch` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_infection/init.lua:165 | eklentinin kendi adı | - |
| `UseHands` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_needler/shared.lua:14 | doğrulandı | weapons/weapon_vj_357.lua:20 |
| `Visible` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_combat/init.lua:468 | doğrulandı | vj_base/ai/core.lua:125 |
| `VJ.AddCategoryInfo` | VJ.* fonksiyonu | autorun/vj_halo3flood_spawn.lua:34 | doğrulandı | autorun/vj_controls.lua:26 |
| `VJ.AddClientConVar` | VJ.* fonksiyonu | autorun/vj_halo3flood_spawn.lua:730 | doğrulandı | autorun/vj_controls.lua:187 |
| `VJ.AddConVar` | VJ.* fonksiyonu | autorun/vj_halo3flood_spawn.lua:719 | doğrulandı | autorun/vj_controls.lua:174 |
| `VJ.AddNPC` | VJ.* fonksiyonu | autorun/vj_halo3flood_spawn.lua:35 | doğrulandı | autorun/vj_controls.lua:75 |
| `VJ.AddNPCWeapon` | VJ.* fonksiyonu | autorun/vj_halo3flood_spawn.lua:22 | doğrulandı | autorun/vj_controls.lua:112 |
| `VJ.AddPlugin` | VJ.* fonksiyonu | autorun/vj_halo3flood_spawn.lua:862 | doğrulandı | autorun/vj_controls.lua:16 |
| `VJ.ANIM_TYPE_GESTURE` | VJ.* fonksiyonu | entities/npc_vj_flood_combat/init.lua:537 | doğrulandı | vj_base/enums.lua:132 |
| `VJ.AnimDuration` | VJ.* fonksiyonu | autorun/vj_halo3flood_spawn.lua:306 | doğrulandı | vj_base/funcs.lua:351 |
| `VJ.ApplyRadiusDamage` | VJ.* fonksiyonu | entities/npc_vj_flood_carrier/init.lua:159 | doğrulandı | vj_base/funcs.lua:695 |
| `VJ.ATTACK_STATE_STARTED` | VJ.* fonksiyonu | entities/npc_vj_flood_combat/init.lua:524 | doğrulandı | vj_base/enums.lua:77 |
| `VJ.ATTACK_TYPE_LEAP` | VJ.* fonksiyonu | entities/npc_vj_flood_carrier/init.lua:189 | doğrulandı | vj_base/enums.lua:71 |
| `VJ.ATTACK_TYPE_MELEE` | VJ.* fonksiyonu | entities/npc_vj_flood_carrier/init.lua:176 | doğrulandı | vj_base/enums.lua:69 |
| `VJ.BLOOD_COLOR_YELLOW` | VJ.* fonksiyonu | entities/npc_vj_flood_combat/init.lua:16 | doğrulandı | vj_base/enums.lua:145 |
| `VJ.CalculateTrajectory` | VJ.* fonksiyonu | entities/npc_vj_flood_mortar/init.lua:62 | doğrulandı | vj_base/funcs.lua:497 |
| `VJ.Color2Byte` | VJ.* fonksiyonu | entities/npc_vj_flood_carrier/init.lua:99 | doğrulandı | vj_base/funcs.lua:851 |
| `VJ.CreateSound` | VJ.* fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:286 | doğrulandı | vj_base/funcs.lua:74 |
| `VJ.EmitSound` | VJ.* fonksiyonu | autorun/vj_halo3flood_spawn.lua:350 | doğrulandı | vj_base/funcs.lua:89 |
| `VJ.GetNearestDistance` | VJ.* fonksiyonu | entities/npc_vj_flood_carrier/init.lua:195 | doğrulandı | vj_base/funcs.lua:172 |
| `VJ.HasValue` | VJ.* fonksiyonu | autorun/vj_halo3flood_spawn.lua:100 | doğrulandı | vj_base/funcs.lua:54 |
| `VJ.PICK` | VJ.* fonksiyonu | autorun/vj_halo3flood_spawn.lua:197 | doğrulandı | vj_base/funcs.lua:28 |
| `VJ.SET` | VJ.* fonksiyonu | entities/npc_vj_flood_carrier/init.lua:46 | doğrulandı | vj_base/funcs.lua:43 |
| `VJ.STOPSOUND` | VJ.* fonksiyonu | entities/npc_vj_flood_egg/init.lua:110 | doğrulandı | vj_base/funcs.lua:70 |
| `VJ_AddBioMass` | VJ_* global | autorun/vj_halo3flood_spawn.lua:102 | eklentinin kendi adı | - |
| `VJ_ADDTOMENU_HALOFLOOD` | VJ_* global | autorun/vj_halo3flood_spawn.lua:854 | eklentinin kendi adı | - |
| `VJ_BEHAVIOR_PASSIVE_NATURE` | VJ_* global | entities/npc_vj_flood_egg/init.lua:12 | doğrulandı | vj_base/enums.lua:57 |
| `VJ_BioMass` | VJ_* global | autorun/vj_halo3flood_spawn.lua:545 | eklentinin kendi adı | - |
| `VJ_CreateBoneMerge` | VJ_* global | autorun/vj_halo3flood_spawn.lua:126 | eklentinin kendi adı | - |
| `VJ_CreateFloodForm` | VJ_* global | autorun/vj_halo3flood_spawn.lua:243 | eklentinin kendi adı | - |
| `VJ_EnhancedFlood` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:133 | eklentinin kendi adı | - |
| `VJ_FLOOD_BIOCOST` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:123 | eklentinin kendi adı | - |
| `VJ_Flood_DamageResistance` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:167 | eklentinin kendi adı | - |
| `VJ_FLOOD_MAXPROTOFLOOD` | VJ_* global | entities/npc_vj_flood_hivemind/init.lua:23 | eklentinin kendi adı | - |
| `VJ_FLOOD_NODEPOS` | VJ_* global | autorun/vj_halo3flood_spawn.lua:20 | eklentinin kendi adı | - |
| `VJ_Flood_SpeedBoost` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:177 | eklentinin kendi adı | - |
| `VJ_FloodDir_Music` | VJ_* global | entities/sent_vj_flood_director/cl_init.lua:13 | eklentinin kendi adı | - |
| `VJ_FloodEnhanceFX` | VJ_* global | autorun/vj_halo3flood_spawn.lua:129 | eklentinin kendi adı | - |
| `VJ_FloodInfect` | VJ_* global | autorun/vj_halo3flood_spawn.lua:435 | eklentinin kendi adı | - |
| `VJ_FloodInfectCorpse` | VJ_* global | autorun/vj_halo3flood_spawn.lua:155 | eklentinin kendi adı | - |
| `VJ_Halo3_IsAlreadyInfected` | VJ_* global | autorun/vj_halo3flood_spawn.lua:249 | eklentinin kendi adı | - |
| `VJ_Halo_Gravemind` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:560 | eklentinin kendi adı | - |
| `VJ_HALOFLOOD_ALL` | VJ_* global | autorun/vj_halo3flood_spawn.lua:838 | eklentinin kendi adı | - |
| `VJ_HALOFLOOD_MAIN` | VJ_* global | autorun/vj_halo3flood_spawn.lua:786 | eklentinin kendi adı | - |
| `VJ_ID_Boss` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_hivemind/init.lua:14 | doğrulandı | vj_base/ai/base_tank.lua:8 |
| `VJ_IgnoreFloodInfection` | VJ_* global | autorun/vj_halo3flood_spawn.lua:250 | eklentinin kendi adı | - |
| `VJ_IsBeingControlled` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:559 | doğrulandı | vj_base/ai/core.lua:97 |
| `VJ_IsMuffinInfected` | VJ_* global | autorun/vj_halo3flood_spawn.lua:75 | eklentinin kendi adı | - |
| `VJ_MOVETYPE_GROUND` | VJ_* global | autorun/vj_halo3flood_spawn.lua:233 | doğrulandı | vj_base/enums.lua:47 |
| `VJ_MOVETYPE_STATIONARY` | VJ_* global | autorun/vj_halo3flood_spawn.lua:189 | doğrulandı | vj_base/enums.lua:50 |
| `VJ_NextPushInfectionOffT` | VJ_* global | autorun/vj_halo3flood_spawn.lua:76 | eklentinin kendi adı | - |
| `VJ_NPC_Class` | VJ_* global | autorun/vj_halo3flood_spawn.lua:100 | doğrulandı | entities/npc_vj_creature_base/init.lua:98 |
| `VJ_Old_CallForHelpDistance` | VJ_* global | entities/npc_vj_flood_hivemind/init.lua:262 | eklentinin kendi adı | - |
| `VJ_Old_LeapAttackDamage` | VJ_* global | entities/npc_vj_flood_hivemind/init.lua:267 | eklentinin kendi adı | - |
| `VJ_Old_MeleeAttackDamage` | VJ_* global | entities/npc_vj_flood_hivemind/init.lua:265 | eklentinin kendi adı | - |
| `VJ_Owner` | VJ_* global | autorun/vj_halo3flood_spawn.lua:462 | eklentinin kendi adı | - |
| `VJ_PlayerInfection` | VJ_* global | autorun/vj_halo3flood_spawn.lua:696 | eklentinin kendi adı | - |
| `VJ_SetClearPos` | VJ_* global | autorun/vj_halo3flood_spawn.lua:180 | eklentinin kendi adı | - |
| `VJ_STATE_FREEZE` | VJ_* global | entities/npc_vj_flood_combat/init.lua:517 | doğrulandı | vj_base/enums.lua:61 |
| `VJ_STATE_ONLY_ANIMATION_NOATTACK` | VJ_* global | autorun/vj_halo3flood_spawn.lua:191 | doğrulandı | vj_base/enums.lua:64 |
| `VJ_SwitchController` | VJ_* global | autorun/vj_halo3flood_spawn.lua:685 | eklentinin kendi adı | - |
| `VJ_TestYouDied` | VJ_* global | autorun/vj_halo3flood_spawn.lua:122 | eklentinin kendi adı | - |
| `VJ_TheController` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:573 | doğrulandı | vj_base/ai/core.lua:99 |
| `VJ_TheControllerBullseye` | ENT/SWEP/self alanı-fonksiyonu | entities/npc_vj_flood_carrier/init.lua:209 | doğrulandı | vj_base/ai/core.lua:101 |
| `VJ_TheControllerEntity` | ENT/SWEP/self alanı-fonksiyonu | autorun/vj_halo3flood_spawn.lua:688 | doğrulandı | vj_base/ai/core.lua:100 |
| `WorldModel` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:12 | doğrulandı | weapons/weapon_vj_357.lua:15 |
| `WorldModel_CustomPositionAngle` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:21 | doğrulandı | weapons/weapon_vj_ak47.lua:13 |
| `WorldModel_CustomPositionOrigin` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:22 | doğrulandı | weapons/weapon_vj_ak47.lua:14 |
| `WorldModel_UseCustomPosition` | ENT/SWEP/self alanı-fonksiyonu | weapons/weapon_vj_halo_br/shared.lua:20 | doğrulandı | weapons/weapon_vj_ak47.lua:12 |
