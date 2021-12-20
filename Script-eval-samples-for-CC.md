Samples of evals written in 'txrules' script extension language adapted for cryptoconditions support.
Eval scripts are stored in an opreturn output of dedicated transactions and referred by their txids in the eval condition.

### EvalTokens 
EvalTokens sample validates token creation and token transfer transactions providing creation is done properly and the token balance is correct
```
// EvalTokens:
createCount = 0
tokenDecodeParams = "funcid:S,tokenid:H"
createParams = None
// check if token create
FOR (vout : _evaTx.vout) {
    IF (vout.scriptPubKey.isCC)  {
        evalToken = vout.scriptPubKey.condition.findEval(_ThisEvalId)
        createParams = DecodeScript(evalToken.params, tokenDecodeParams)
        IF (createParams.funcid == 'create')  {
            createCount = createCount + 1
            IF (createCount > 1) 
                Exit(False, "more than one create token output")
        }
    }
}

IF (createCount > 0)
{
    hasTokenVins = false
    FOR (vin : _evaTx.vin) {
        IF (vin.scriptSig.isCC)  {
            IF (!IsEmpty(vin.scriptSig.fulfilment.findEval(_ThisEvalId)))
                hasTokenVins = true
        }
    } 
    IF (hasTokenVins) 
        Exit(false, "token create cannot have eval tokens inputs") 
    IF (TotalPubKeyNormalInputs(_evaTx, createParams.creatorpk) <= 0)
        Exit(false, "no inputs signed by token creator") 
    Exit(true)
}    

IF (_nIn < 0) 
    Exit(False, "no cc inputs")

tokenid = None
prevOutput = GetTransaction(_evaTx.vin[_nIn].hash).vout[_evaTx.vin[_nIn].n]
IF (DecodeScript(prevOutput.scriptPubKey.condition.findEval(_ThisEvalId).params, tokenDecodeParams).funcid == 'create') 
    tokenid = _evaTx.vin[_nIn].hash
ELSE 
    tokenid = DecodeScript(prevOutput.scriptPubKey.condition.findEval(_ThisEvalId).params, tokenDecodeParams).tokenid
IF (!tokenid) 
    Exit(false, "empty tokenid in prev output")

// check if token inputs == outputs for this tokenid:
inputs = 0
FOR (vin : _evaTx.vin) {
    IF (vin.scriptSig.isCC)  {
        evalToken = vin.scriptSig.fulfilment.findEval(_ThisEvalId)
        tokenParams = DecodeScript(evalToken.params(tokenDecodeParams).funcid == 'transfer')
        IF (tokenParams.tokenid == tokenid)
            inputs = inputs + GetTransaction(vin.hash).vout[vin.n].nValue
    }
}

outputs = 0
FOR (vout : _evaTx.vout) {
    IF (vout.scriptPubKey.isCC)  {    
        evalToken = vout.scriptPubKey.condition.findEval(_ThisEvalId)
        tokenParams = DecodeScript(evalToken.params(tokenDecodeParams).funcid == 'transfer')
        IF (tokenParams.funcid == 'transfer')  {
            IF (tokenParams.tokenid == tokenid)
                outputs = outputs + vout.nValue
        }
        ELSE
            Exit(False, "invalid token operation")
    }
}
Exit(inputs > 0 && inputs == outputs, "not balanced or empty token amount")
```

### EvalAsk
EvalAsk sample: lock tokens and unlock if the price set is paid (fill ask), partial fill ask and cancel ask are supported.
This eval works in combination with EvalTokens eval and must be added together as 2of2 conditions
```
// EvalAsk:
askCount = 0
askOutput = None
askDecodeParams = "funcid:S,tokenid:H,creatorpk:B,price:V"
tokenDecodeParams = "funcid:S,tokenid:H"
FOR (vout : _evaTx.vout) {
    IF (vout.scriptPubKey.isCC)  {    
        IF (vout.scriptPubKey.condition.findEval(_ThisEvalId))   {
            askCount = askCount + 1
            IF (askCount > 1) 
                Exit(False, "more than one ask output")
            askOutput = vout
        }
    }
}

askParams = DecodeOpReturn(_evaTx.vout[_evaTx.vout.len-1], askDecodeParams)
IF (!askParams)
    Exit(False, 'no opreturn in ask')

IF (askOutput && askParams.funcid == 'createask')  
{
    IF (askParams.tokenid != DecodeScript(askOutput.scriptPubKey.condition.findEval(_ThisEvalId).params, tokenDecodeParams).tokenid)
        Exit(False, "no valid token in ask create output)
    IF (askParams.price <= 0)
        Exit(False, "invalid price in ask create output)
    IF (TotalPubKeyNormalInputs(_evaTx, askParams.creatorpk) <= 0)
        Exit(false, "no inputs signed by ask creator") 

    hasMyCCVins = false
    FOR (vin : _evaTx.vin) {
        IF (vin.scriptSig.isCC)  {
            IF (!IsEmpty(vin.scriptSig.fulfilment.findEval(_ThisEvalId)))
                hasMyCCVins = true
        }
    } 
    IF (hasMyCCVins)        
        Exit(false, "ask create cannot have eval ask inputs") 
    Exit(True)
}
IF (_nIn < 0) 
    Exit(False, "no cc inputs")

prevTx = GetTransaction(_evaTx.vin[_nIn].hash)
prevOutput = prevTx.vout[_evaTx.vin[_nIn].n]
prevOpReturn = prevTx.vout[prevTx.vout.len-1]

prevAskParams = DecodeOpReturn(prevOpReturn, askDecodeParams)
IF (prevAskParams.funcid != 'fillask' && prevAskParams.funcid != 'createask') 
    Exit(False, 'invalid previous funcid')

// get normal spending
normalCreatorAmount = 0
FOR (vout : _evaTx.vout) {
    IF (!vout.scriptPubKey.isCC)
        IF (GetScriptAddress(vout.scriptPubKey) == GetScriptAddress(GetScriptForRawPubKey(askParams.creatorpk)))
            normalCreatorAmount += normalCreatorAmount + vout.nValue
}

mustPaidAmount = 0
IF (askOutput) 
{
    IF (askParams.funcid == 'fillask')  
    {
        IF (!askOutput.scriptPubKey.condition != prevOutput.scriptPubKey.condition) 
            Exit(False, "prev and next ask conditions not equal")
        IF (!askParams.tokenid || askParams.tokenid != DecodeScript(askOutput.scriptPubKey.condition.findEval(EVAL_TOKEN).params, tokenDecodeParams).tokenid)
            Exit(False, "no matching token eval in the ask output)
        IF (prevAskParams.tokenid != askParams.tokenid)
            Exit(False, "fillask tokenid changed")
        IF (prevAskParams.price != askParams.price)
            Exit(False, "fillask price changed")
        IF (prevAskParams.creatorpk != askParams.creatorpk)
            Exit(False, "fillask creatorpk changed")

        mustPaidAmount = (prevOutput.nValue - askOutput.nValue) * askParams.price
    }
    ELSE 
        Exit(False, "invalid ask operation") 
}
ELSE
{
    IF (opreturn.funcid == 'fillask')  {
        mustPaidAmount = prevOutput.nValue * askParams.price
    }
    ELSE IF (askParams.funcid == 'cancelask') {
        tokenSelfAddress = GetScriptAddress(MakeCC1of2Vout(EVAL_TOKEN, askParams.creatorpk, 0)))
        tokenSelfAmount = 0
        FOR (vout : _evaTx.vout) {
            IF (vout.scriptPubKey.isCC)
                IF (GetScriptAddress(vout.scriptPubKey) == tokenSelfAddress && askParams.tokenid != DecodeScript(vout.scriptPubKey.condition.findEval(EVAL_TOKEN).params, tokenDecodeParams).tokenid)
                    tokenSelfAmount += tokenSelfAmount + vout.nValue
        }
        Exit(tokenSelfAmount == prevOutput.nAmount, "invalid token amount paid to ask creator for cancel")
    }
    ELSE 
        Exit(False, "invalid ask operation") 
}
Exit(normalCreatorAmount >= mustPaidAmount, "invalid normal amount paid to ask creator")  
```