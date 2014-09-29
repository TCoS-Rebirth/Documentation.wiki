This is how the client processes the Creation of Characters.
I left out a few delegate properties and constants.

```
function CheckInput ()
{
  local string lName;
  local bool IsValid;

  lName = GUI_EditBox(mComponents[0]).GetText();
  IsValid = IsValidName(lName); // 0x0000002C : 0x001C
  if (! lName != GUI_EditBox(mComponents[0]).GetText() ) goto JL0069;
  GUI_EditBox(mComponents[0]).SetText(lName);
  if (! IsValid ) goto JL00A4;
  if (! (mSelectedSkills.Length > 0) && (mSelectedClass > 0) ) goto JL00A1;
  mComponents[2].SetEnabled(True);
  goto JL00A1; 
  goto JL00B7; 
  mComponents[2].SetEnabled(False); 
}
function bool CompleteCharacterCreation ( aButton)
{
  mDesktop.ShowWindow(GUI_Window(mComponents[3]).mWindowHandle,2);
  if (! mLastStatus ) goto JL0049;
  mDesktop.HideAllWindows();
  OnCompletion();
  return True;
}
function bool ComponentFocusChanged (bool newState)
{
  CheckInput(); 
  return True; 
}
function bool CreateCharacter ( aButton)
{
  local  GameInfo;

  GameInfo = Character_GameInfo(GetPlayerController().GetGameInfo());
  GameInfo.__HandleCharacterCreationResult__Delegate = HandleCharacterCreationResult;
  mDesktop.ShowWindow(GUI_Window(mComponents[3]).mWindowHandle,Class'GUI_BaseDesktop'.1);
  SetProgress(90);
  characterAppearance = GetPreviewAppearance();
  Game_PlayerAppearance(characterAppearance).GetLODData(LODData0,LODData1,LODData2,LODData3);
  GameInfo.cl_CreateCharacter(LODData0,LODData1,LODData2,LODData3,GUI_EditBox(mComponents[0]).GetText(),mSelectedClass - 1,mSelectedSkills[0].GetResourceId(),mSelectedSkills[1].GetResourceId(),mSelectedSkills[2].GetResourceId(),mSelectedSkills[3].GetResourceId(),mSelectedSkills[4].GetResourceId(),mRangedWeapon);
  GUI_Label(mComponents[4]).SetText(Class'SBGuiStrings'.Default.Please_wait___.Text);
  mStatus.SetText(Class'SBGuiStrings'.Default.Trying_to_create_your_character_.Text);
  mComponents[6].SetEnabled(False);
  return False;
}
function bool EnterHandler ( editBox)
{
  CheckInput();
  mDesktop.NextTabStop();
  return True;
}
function FadeIn (optional float FadeTime)
{
  mComponents[7].SetVisible(True);
}
function FadeOut (optional float FadeTime)
{
}
function HandleCharacterCreationResult (bool aSuccess, string aMessage)
{
  mLastStatus = aSuccess;
  if (! aSuccess ) goto JL006D;
  SetProgress(100);
  GUI_Label(mComponents[4]).SetText(Class'SBGuiStrings'.Default.Success_.Text);
  mStatus.SetText(Class'SBGuiStrings'.Default.Your_new_character_has_been_created_successfully__.Text);
  goto JL00AB; // 0x0000005E : 0x006A
  GUI_Label(mComponents[4]).SetText(Class'SBGuiStrings'.Default.Failed_.Text);
  mStatus.SetText(aMessage);
  mComponents[6].SetEnabled(True);
}
function Initialize ()
{
  mComponentStyle = mComponentStyle | 524288 | 4096;
  Super.Initialize();
  mMainPane.SetVisible(False);
  mButtonPage.SetVisible(False);
  mWindowTitle = "HUD_CC_CreateCharacter";
  LoadGEDData();
  SetPosition(-9999.0,-9999.0,0.0,0.0);
  SetStdBackground(Class'GUI_BaseDesktop'.2);
}
native function bool IsValidName (out string aName);
function LoadGEDData ()
{
  local  Editor;

  Editor = GED_Editor(mDesktop.GetStdWindow(Class'GUI_BaseDesktop'.45));
  if (! Editor.ResolveComponents(mGEDfiles,mComponentReferences,mComponents) ) goto JL0158;
  GUI_Button(mComponents[1]). = PreviousStage;
  GUI_Button(mComponents[2]). = CreateCharacter;
  GUI_Button(mComponents[6]). = CompleteCharacterCreation;
  GUI_EditBox(mComponents[0]). = ComponentFocusChanged;
  GUI_EditBox(mComponents[0]). = EnterHandler;
  GUI_EditBox(mComponents[0]). = TextChanged;
  mComponents[6].SetEnabled(False);
  mStatus = GUI_TextCtrl(mComponents[8]);
  mStatus.mLabelStyle = mStatus.mLabelStyle | 4096; 
  mStatus.mLabelStyle = mStatus.mLabelStyle | 512;
}
delegate OnCompletion ();
event OnComponentDestroyed ()
{
  Character_GameInfo(GetPlayerController().GetGameInfo()).__HandleCharacterCreationResult__Delegate = None;
  Super.OnComponentDestroyed();
}
delegate bool OnPreviousStage ( aButton);
function bool PreviousStage ( aButton)
{
  return OnPreviousStage(aButton);
}
function bool ResetValues ( aButton)
{
  GUI_EditBox(mComponents[0]).SetText("");
  GUI_Button(mComponents[2]).SetEnabled(False);
  mStatus.SetText("");
  return True;
}
function SetInfoText ()
{
  OnSetInfoText(Class'SBGuiStrings'.Default.You_can_chose_a_name_for_your_character_here.Text,"");
}
function SetProgress (int Progress)
{
  if (! Progress == 100 ) goto JL0032;
  GUI_Bar(mComponents[5]).SetProgress(Progress,100.0);
  goto JL005A; // 0x0000003F : 0x002F
  GUI_Bar(mComponents[5]).SetProgressTarget(Progress,100.0,2.0);
}
function SetSelectedClass (int aClass)
{
  mSelectedClass = aClass;
}
function SetSkills ()
{
  mSelectedSkills.Length = 0;
  i = 0;
  if (! i < selectedSkills.Length ) goto JL0040;
  mSelectedSkills[i] = selectedSkills[i];
  i++;
  goto JL000F;
}
function bool TextChanged ( editBox)
{
  CheckInput();
  return True;
}
```