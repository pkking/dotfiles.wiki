```c
s32 MSGOBJ_FillItemUnsigned(void *pMsgObj, u32 uiRecordId, u32 uiItemId, u32 uiItemIndex,
                            u64 ullVal, u32 uiValLen, u16 usType)
{
    MSGOBJ_ITEM_S *pItem     = NULL;
    MSGOBJ_RECORD_S *pRecord = NULL;
    MSGOBJ_S *pObj           = pMsgObj;

    pItem = GET_ITEM_BY_ID(pObj, uiRecordId, uiItemIndex);
    switch (uiValLen)
    {
        /* 根据目标类型进行转换 */
        case sizeof(u8):
        {
            pItem->Value.ullLong = (u8)ullVal;
            break;
        }
        case sizeof(u16):
        {
            pItem->Value.ullLong = (u16)ullVal;
            break;
        }
        case sizeof(u32):
        {
            pItem->Value.ullLong = (u32)ullVal;
            break;
        }
        case sizeof(u64):
        {
            pItem->Value.ullLong = ullVal;
            break;
        }
        default:
            return RET_ERR;
    }

    /* 填写Item信息，长度为U16类型 */
    pItem->usType = usType;
    pItem->usCmo = uiItemId & MSGOBJ_ITEM_ID_MASK;

    pRecord = GET_RECORD_BY_ID(pMsgObj, uiRecordId);

    /* 如果该字段被重复设置，那么record长度要减去原来的长度 */
    if (0 != pItem->usLength)
    {
        pRecord->usLength -= (pItem->usLength + MSGOBJ_ITEM_HEAD_LEN);
    }

    pItem->usLength = (u16)uiValLen;
    pRecord->usLength += ((u16)uiValLen + MSGOBJ_ITEM_HEAD_LEN);

    return RET_OK;
}


s32 MSGOBJ_FillItemSigned(void *pMsgObj, u32 uiRecordId, u32 uiItemId, u32 uiItemIndex,
                          s64 llVal, u32 uiValLen, u16 usType)
{
    MSGOBJ_ITEM_S *pItem     = NULL;
    MSGOBJ_RECORD_S *pRecord = NULL;
    MSGOBJ_S *pObj           = pMsgObj;

    pItem = GET_ITEM_BY_ID(pObj, uiRecordId, uiItemIndex);
    switch (uiValLen)
    {
        /* 根据目标类型进行转换 */
        case sizeof(s8):
        {
            pItem->Value.llLong = (s8)llVal;
            break;
        }
        case sizeof(s16):
        {
            pItem->Value.llLong = (s16)llVal;
            break;
        }
        case sizeof(s32):
        {
            pItem->Value.llLong = (s32)llVal;
            break;
        }
        case sizeof(s64):
        {
            pItem->Value.llLong = llVal;
            break;
        }
        default:
            return RET_ERR;
    }

    /* 填写Item信息，长度为U16类型 */
    pItem->usType = usType;
    pItem->usCmo = uiItemId & MSGOBJ_ITEM_ID_MASK;

    pRecord = GET_RECORD_BY_ID(pMsgObj, uiRecordId);

    /* 如果该字段被重复设置，那么record长度要减去原来的长度 */
    if (0 != pItem->usLength)
    {
        pRecord->usLength -= (pItem->usLength + MSGOBJ_ITEM_HEAD_LEN);
    }

    pItem->usLength = (u16)uiValLen;
    pRecord->usLength += ((u16)uiValLen + MSGOBJ_ITEM_HEAD_LEN);

    return RET_OK;
}

s32 MSGOBJ_GetInsertIndexByItemID(void *pMsgObj,
                                  u32 uiRecordId,
                                  u32 uiItemId,
                                  u32 *uiDesIndex)
{
    u32 uiCurIndex       = 0;
    u32 uiItemIDForReal  = uiItemId & MSGOBJ_ITEM_ID_MASK;
    MSGOBJ_S *pObj       = pMsgObj;
    MSGOBJ_ITEM_S *pItem = GET_ITEM_BY_ID(pMsgObj, uiRecordId, uiCurIndex);

    while ((pItem->usLength != 0)
           && (uiItemIDForReal != (u32)(pItem->usCmo)))
    {
        uiCurIndex++;

        if (uiCurIndex >= pObj->uiItemNum)
        {
            return RET_ERR;
        }

        pItem = GET_ITEM_BY_ID(pMsgObj, uiRecordId, uiCurIndex);
    }

    *uiDesIndex = uiCurIndex;

    return RET_OK;
}

s32 MSGOBJ_GetItemIndexByID(void *pMsgObj,
                            u32 uiRecordId,
                            u32 uiItemId,
                            u32 *uiDesIndex)
{
    u32 uiCurIndex       = 0;
    u32 uiItemIDForReal  = uiItemId & MSGOBJ_ITEM_ID_MASK;
    MSGOBJ_S *pObj       = pMsgObj;
    MSGOBJ_ITEM_S *pItem = GET_ITEM_BY_ID(pMsgObj, uiRecordId, uiCurIndex);

    while ((pItem->usLength != 0)
           && (uiItemIDForReal != (u32)(pItem->usCmo)))
    {
        uiCurIndex++;

        if (uiCurIndex >= pObj->uiItemNum)
        {
            return RET_ERR;
        }

        pItem = GET_ITEM_BY_ID(pMsgObj, uiRecordId, uiCurIndex);
    }

    if (uiItemIDForReal == (u32)(pItem->usCmo))
    {
        *uiDesIndex = uiCurIndex;
        return RET_OK;
    }

    return RET_ERR;
}

void *MSGOBJ_CreateSub(u32 uiMaxRecord,
                        u32 uiMaxItemId,
                        const char *v_pFunction,
                        u32 v_uiLine,
                        u64 v_ullCallerAddr)
{
    u32  uiObjSize       = 0;
    MSGOBJ_S *pObjMem    = NULL;
    void *pObjTmp        = NULL; /* 为了处理pclint误报，定义临时变量 */
    u32   uiMaxItemIndex = 0;

    if ((0 == uiMaxRecord) || (uiMaxRecord > MSGOBJ_MAX_RECORD_NUM))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0035, "The input param(max-record-num "
               "%u, max-item-num %u) is invalid when create obj at line (%u) of function (%s).",
               uiMaxRecord, uiMaxItemId, v_uiLine, v_pFunction);
        return NULL;
    }

    uiMaxItemIndex = (uiMaxItemId >= MSGOBJ_MAX_ITEM_NUM) ? MSGOBJ_MAX_ITEM_NUM : MSGOBJ_ITEM_NUM(uiMaxItemId);

    /* 内存 = obj头 + ((rec头 + (item * 数量)) * 数量) */
    uiObjSize = sizeof(MSGOBJ_S) + ((sizeof(MSGOBJ_RECORD_S) + (sizeof(MSGOBJ_ITEM_S) * uiMaxItemIndex)) * uiMaxRecord);

    if (0 == v_ullCallerAddr)
    {
        v_ullCallerAddr = MEM_FUN_CALLER;
    }

    pObjTmp = DF_MemAlloc(g_MSG_ucMemPtNo, uiObjSize);
    if (NULL == pObjTmp)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0036, "The (%u) line of (%s) allocate buffer for message object failed.", v_uiLine, v_pFunction);
        return NULL;
    }

    /* 初始化 */
    OM_memset_s(pObjTmp, uiObjSize, 0, uiObjSize);

    pObjMem = pObjTmp;
    pObjMem->uiMagic = MSG_OBJ_MAGIC;
    pObjMem->uiRecordNum = uiMaxRecord;
    pObjMem->uiItemNum = uiMaxItemIndex;

    return pObjMem;
}



s32 MSGOBJ_GetObjInfoSub(void *pMsgObj, u32 *puiMsgLength,
                            u32 *puiMaxRecord, u64 *pullFirstOpCode,
                            const char *v_pFunction, u32 v_uiLine)
{
    u32 uiRecIndex;
    u32 uiMsgLength = 0;
    MSGOBJ_S *pObj = pMsgObj;
    MSGOBJ_RECORD_S *pRecord = NULL;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0037, "The object is invalid which is input at (%u) line of function (%s) when getting object information.", v_uiLine, v_pFunction);
        return RET_ERR;
    }

    if (NULL != puiMsgLength)
    {
        /* 遍历Record计算编码后长度 */
        for (uiRecIndex = 0; uiRecIndex < pObj->uiRecordNum; uiRecIndex++)
        {
            pRecord = GET_RECORD_BY_ID(pMsgObj, uiRecIndex);

            /* 如果长度不为0，则认为有Item使用，Record内容 + 头长度 */
            if (0 != pRecord->usLength)
            {
                uiMsgLength += (pRecord->usLength + sizeof(MSGOBJ_RECORD_S));
            }
            else if (0 != pRecord->ullOpCode) /* 仅Opcode有效，则只计算头长度 */
            {
                uiMsgLength += sizeof(MSGOBJ_RECORD_S);
            }
        }

        /* 输出参数并更新Obj有效长度 */
        *puiMsgLength = uiMsgLength;
        pObj->uiMsgLength = uiMsgLength;
    }

    if (NULL != puiMaxRecord)
    {
        *puiMaxRecord = pObj->uiRecordNum;
    }

    /* 第一个Record的地址 */
    pRecord = (void *)(pObj->aucRecords); /* 数组转为void指针 */
    if (NULL != pullFirstOpCode)
    {
        *pullFirstOpCode = pRecord->ullOpCode;
    }

    return RET_OK;
}

void MSGOBJ_FillDataInMsg(void *pMsgObj, void *pMsg)
{
    u32 uiRecIndex, uiItemIndex;
    MSGOBJ_S *pObj = pMsgObj;
    MSGOBJ_RECORD_S *pRecord = NULL;
    MSGOBJ_ITEM_S *pItem = NULL;
    void *pMsgTmp = pMsg;

    /* 本函数为MSGOBJ_Encode的子函数，参数合法性有保证，不再检查 */
    /* 遍历obj，拷贝内容到msg */
    for (uiRecIndex = 0; uiRecIndex < pObj->uiRecordNum; uiRecIndex++)
    {
        pRecord = GET_RECORD_BY_ID(pMsgObj, uiRecIndex);

        /* 没有Opcode，也没有Item */
        if ((0 == pRecord->ullOpCode) && (0 == pRecord->usLength))
        {
            continue;
        }

        ((MSGOBJ_RECORD_S*)pMsgTmp)->ullOpCode = pRecord->ullOpCode;
        ((MSGOBJ_RECORD_S*)pMsgTmp)->usLength = pRecord->usLength;

        /* 偏移到数据区，转换为char *进行偏移 */
        pMsgTmp = (char *)pMsgTmp + sizeof(MSGOBJ_RECORD_S);

        /* 没有填*/
        if (0 == pRecord->usLength)
        {
            continue;
        }

        /* 填写了Item */
        for (uiItemIndex = 0; uiItemIndex < pObj->uiItemNum; uiItemIndex++)
        {
            pItem = GET_ITEM_BY_ID(pMsgObj, uiRecIndex, uiItemIndex);
            if (0 == pItem->usLength)   /* Item即表示到最后一个有效Item */
            {
                break;
            }

            /* 数据块和字符串处理方法一致 */
            if ((MSGOBJ_ITEM_TYPE_BLOB == pItem->usType) || IS_STRING_ITEM_TYPE(pItem->usType))
            {
                OM_memcpy_s(&(((MSGOBJ_ITEM_S *)pMsgTmp)->Value.ullLong), pItem->usLength, pItem->Value.pData, pItem->usLength);
            }
            /* 有符号数和无符号数处理方法一致 */
            else if (IS_UNSIGNED_ITEM_TYPE(pItem->usType) || (MSGOBJ_ITEM_TYPE_SIGNED == pItem->usType))
            {
                OM_memcpy_s(&(((MSGOBJ_ITEM_S *)pMsgTmp)->Value.ullLong), pItem->usLength, &(pItem->Value.ullLong), pItem->usLength);
            }
            /* 类型错误，忽略该ITEM，继续处理下一个Item */
            else
            {
                DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0038, "Data type (%u) is invalid.", pItem->usType);
                continue;
            }

            /* 类型正确，填入类型、ID、长度到消息体中 */
            ((MSGOBJ_ITEM_S *)pMsgTmp)->usType = pItem->usType;
            ((MSGOBJ_ITEM_S *)pMsgTmp)->usCmo = pItem->usCmo;
            ((MSGOBJ_ITEM_S *)pMsgTmp)->usLength = pItem->usLength;

            /* 移动指针到未填充区域，转换为char *偏移 */
            pMsgTmp = (char *)pMsgTmp + (pItem->usLength + MSGOBJ_ITEM_HEAD_LEN);
        }
    }
}


void MSGOBJ_SetError(void *pMsgObj, s32 iErrorCode)
{
    MSGOBJ_S *pObj = pMsgObj;

    pObj->iErrFlag = iErrorCode;
}


void MSGOBJ_ClearErrorSub(void *pMsgObj, const char *v_pFunction, u32 v_uiLine)
{
    MSGOBJ_S *pObj = pMsgObj;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0039, "The object is invalid which is input at (%u) line of function (%s) when clearing error.", v_uiLine, v_pFunction);
        return;
    }
    pObj->iErrFlag = 0;
}



s32 MSGOBJ_GetLastErrorSub(void *pMsgObj, const char *v_pFunction, u32 v_uiLine)
{
    MSGOBJ_S *pObj = pMsgObj;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID003B,  "The object is invalid which is input at (%u) line of function (%s) when getting last error.", v_uiLine, v_pFunction);
        return RET_ERR;
    }

    return pObj->iErrFlag;
}


s32 MSGOBJ_CopyObjData(MSGOBJ_S *pOldObj, MSGOBJ_S *pNewObj)
{
    u32 iLoop;

    /* 每个record单独copy */
    for (iLoop = 0; iLoop < pOldObj->uiRecordNum; iLoop++)
    {
        OM_memcpy_s(GET_RECORD_BY_ID(pNewObj, iLoop),
               sizeof(MSGOBJ_RECORD_S) + sizeof(MSGOBJ_ITEM_S) * pOldObj->uiItemNum,
               GET_RECORD_BY_ID(pOldObj, iLoop),
               sizeof(MSGOBJ_RECORD_S) + sizeof(MSGOBJ_ITEM_S) * pOldObj->uiItemNum);
    }

    return RET_OK;
}

void *MSGOBJ_ExtendSub(void *pMsgObj, u32 uiMaxRecord, u32 uiMaxItemId,
                       const char *v_pFunction, u32 v_uiLine)
{
    s32 iRet;
    u32 uiMaxItemIndex = 0;
    MSGOBJ_S *pObj     = pMsgObj;
    MSGOBJ_S *pNewObj  = NULL;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID003D, "The object is invalid which is input at (%u) line of function (%s) when extending object.", v_uiLine, v_pFunction);
        return NULL;
    }

    if (uiMaxRecord < pObj->uiRecordNum)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID003E, "The input param(max-record-num %u, max-item-num %u) is invalid when extending object at line (%u) of function (%s).",
               uiMaxRecord, uiMaxItemId, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return NULL;
    }

    uiMaxItemIndex = uiMaxItemId > MSGOBJ_MAX_ITEM_NUM ? MSGOBJ_MAX_ITEM_NUM : uiMaxItemId + 1;
    if (uiMaxItemIndex <= pObj->uiItemNum)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID00F5, "The input param(max-record-num %u, max-item-num %u) is invalid when extending object at line (%u) of function (%s).",
               uiMaxRecord, uiMaxItemId, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return NULL;
    }

    /* 根据参数创建新obj */
    pNewObj = MSGOBJ_Create(uiMaxRecord, uiMaxItemIndex);
    if (NULL == pNewObj)
    {
        return pNewObj;
    }

    /* copy头并重设 record,item 数量 */
    OM_memcpy_s(pNewObj, sizeof(MSGOBJ_S), pObj, sizeof(MSGOBJ_S));
    pNewObj->uiRecordNum = uiMaxRecord;
    pNewObj->uiItemNum = uiMaxItemIndex;

    /* copy原数据到新obj */
    iRet = MSGOBJ_CopyObjData(pObj, pNewObj);
    if (RET_OK != iRet)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID003F, "Fail to copy date to object when extending object, the caller function is (%s).", v_pFunction);
        MSGOBJ_Destroy(pNewObj);
        return NULL;
    }

    /* 清内存使用记录，释放原obj */
    pObj->usMemIndex = 0;
    OM_memset_s(pObj->apMem, sizeof(void *) * MSGOBJ_MAX_MEM_NUM, 0, sizeof(void *) * MSGOBJ_MAX_MEM_NUM);
    MSGOBJ_Destroy(pObj);

    return pNewObj;
}


s32 MSGOBJ_EncodeSub(void *pMsgObj,
                         void *pMsg,
                         u32 uiMsgMaxLen,
                         const char *v_pFunction,
                         u32 v_uiLine)
{
    s32 iRet;
    MSGOBJ_S *pObj = pMsgObj;
    u32 uiMsgLength = 0;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0040, "The object is invalid which is input at (%u) line of function (%s) when encoding object.", v_uiLine, v_pFunction);
        return RET_ERR;
    }

    if ((NULL == pMsg) || (0 == uiMsgMaxLen))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0041, "The input message is invalid or the message length (%u) is invalid which is input at (%u) line of function (%s) when encoding object.",
                     uiMsgMaxLen, v_uiLine, v_pFunction);
        return RETURN_PARAM_ERROR;
    }

    /* 检查设置过程中是否有错误 */
    if (0 != pObj->iErrFlag)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0042, "There have errors when set item for function (%s).", v_pFunction);
        return RET_ERR;
    }

    /* 获取Obj编码后长度 */
    iRet = MSGOBJ_GetObjInfo(pMsgObj, &uiMsgLength, NULL, NULL);
    if (RET_OK != iRet)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0043, "Fail to get object information for function (%s).", v_pFunction);
        return RET_ERR;
    }

    if (uiMsgLength > uiMsgMaxLen)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0044, "The length (%u) of input object is larger than the real length (%u) from function (%s).",
                 uiMsgMaxLen, uiMsgLength, v_pFunction);
        return RET_ERR;
    }

    /* 填充数据到Msg */
    MSGOBJ_FillDataInMsg(pMsgObj, pMsg);

    return RET_OK;
}



void MSGOBJ_SetRecordOpcodeSub(void *pMsgObj,
                                   u32 uiRecordId,
                                   u64 ullOpcode,
                                   const char *v_pFunction,
                                   u32 v_uiLine)
{
    u32 uiRecIndex;
    MSGOBJ_S *pObj = pMsgObj;
    MSGOBJ_RECORD_S *pRecord = NULL;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0045, "The object is invalid which is input at (%u) line of function (%s) when setting record opcode.", v_uiLine, v_pFunction);
        return;
    }

    if ((MSGOBJ_INVALID_RECORD_ID != uiRecordId)
        && (uiRecordId >= pObj->uiRecordNum))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0046, "The record id (%u) is larger than the max-record-num (%u) when setting object record at line (%u) of function (%s).",
                    uiRecordId, pObj->uiRecordNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    /* 设置所有还是单个Record */
    if (MSGOBJ_INVALID_RECORD_ID == uiRecordId)
    {
        /* 遍历Record设置Opcode */
        for (uiRecIndex = 0; uiRecIndex < ((MSGOBJ_S *)pMsgObj)->uiRecordNum; uiRecIndex++)
        {
            pRecord = GET_RECORD_BY_ID(pMsgObj, uiRecIndex);

            pRecord->ullOpCode = ullOpcode;
        }
    }
    else
    {
        pRecord = GET_RECORD_BY_ID(pMsgObj, uiRecordId);

        pRecord->ullOpCode = ullOpcode;
    }

    return;
}


void *MSGOBJ_GetMem(MSGOBJ_S *pObj, u16 usMemSize)
{
    void *pObjMem = NULL;

    OMM_PTR_ASSERT(pObj, NULL);

    if (0 == usMemSize)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID008B, "Invalid param usMemSize(0).");
        return NULL;
    }

    /* 检查已有的内存是否够用，初次使用则在下面分配 */
    if (usMemSize < pObj->usMemFree)
    {
        /* 找到未用的起始内存地址 */
        pObjMem = (char *)pObj->apMem[pObj->usMemIndex] + MSGOBJ_MIN_MEM_SIZE - pObj->usMemFree;

        /* 更新剩余字节数 */
        pObj->usMemFree -= usMemSize;

        return pObjMem;
    }
    else if ((pObj->usMemIndex + 1) == MSGOBJ_MAX_MEM_NUM) /* 内存已用完 */
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0047, "There does not have enough memory when getting memory, it already used (%d) blocks.", MSGOBJ_MAX_MEM_NUM);
        return NULL;
    }

    if (usMemSize > MSGOBJ_MIN_MEM_SIZE)   /* 大于8k小于30k的独立申请 */
    {
        pObjMem = DF_MemAlloc(g_MSG_ucMemPtNo, usMemSize);
    }
    else                                        /* 小于8k的统一申请后共享 */
    {
        pObjMem = DF_MemAlloc(g_MSG_ucMemPtNo, MSGOBJ_MIN_MEM_SIZE);
    }

    if (NULL == pObjMem)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0048, "Fail to allocate fail memory.");
        return NULL;
    }

    /* 如果第一块内存为NULL，认为是首次分配 */
    if (NULL == pObj->apMem[0])
    {
        pObj->usMemIndex = 0;
    }
    else
    {
        pObj->usMemIndex += 1;
    }

    /* 记录已申请内存信息 */
    pObj->apMem[pObj->usMemIndex] = pObjMem;

    /* 更新剩余内存信息 */
    if (usMemSize > MSGOBJ_MIN_MEM_SIZE)
    {
        pObj->usMemFree = 0;
    }
    else
    {
        pObj->usMemFree = MSGOBJ_MIN_MEM_SIZE - usMemSize;
    }

    return pObjMem;
}

void MSGOBJ_SetItemStringSub_withLenth0(void *pMsgObj, u32 uiRecordId,
                                       u32 uiItemId, u16 usType,
                                       const char *v_pFunction, u32 v_uiLine)
{
    MSGOBJ_S *pObj           = pMsgObj;
    MSGOBJ_ITEM_S   *pItem   = NULL;
    MSGOBJ_RECORD_S *pRecord = NULL;
    s32 iRet                 = RET_ERR;
    u32 uiDesIndex           = 0;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0117, "The object is invalid which is input at (%u) line of function (%s) when setting item string.", v_uiLine, v_pFunction);
        return;
    }

    if (uiRecordId >= pObj->uiRecordNum)
    {
        dump_stack();
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0118, "Parameter(input-record-id %u, input-item-id %u, obj-record-num %u, obj-item-num %u, string-length 0, line %u, FUNC %s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    iRet = MSGOBJ_GetInsertIndexByItemID(pObj, uiRecordId, uiItemId, &uiDesIndex);
    if (RET_ERR == iRet)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0119, "Parameter(input-record-id %u, input-item-id %u, "
               "obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    pItem = GET_ITEM_BY_ID(pMsgObj, uiRecordId, uiDesIndex);
    pItem->usType = usType;
    pItem->usCmo = uiItemId & MSGOBJ_ITEM_ID_MASK;
    pItem->Value.pData = NULL;

    pRecord = GET_RECORD_BY_ID(pMsgObj, uiRecordId);

    /* 如果该字段被重复设置，那么record长度要减去原来的长度 */
    if (0 != pItem->usLength)
    {
        pRecord->usLength -= (pItem->usLength + MSGOBJ_ITEM_HEAD_LEN);
    }

    pItem->usLength = 0;

    /* 更新Record的长度，有效参数 + Item头长度 */
    pRecord->usLength += MSGOBJ_ITEM_HEAD_LEN;

    return;
}


void MSGOBJ_SetItemStringSub_s(void *pMsgObj, u32 uiRecordId,
                                u32 uiItemId, const char *szString, u16 usType,
                                u16 usItemLength, const char *v_pFunction, u32 v_uiLine)
{
    MSGOBJ_S *pObj           = pMsgObj;
    u32      uiIdex          = 0;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID011A, "The object is invalid which is input at (%u) line of function (%s) when setting item string.", v_uiLine, v_pFunction);
        return;
    }

    if (NULL == szString)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID011B, "The input string is NULL at (%u) line of function (%s) when setting item string.", v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    //考虑usItemLength为0的情况，也就是说，正常情况下，item头的长度为4，是不包含item结构中的数据区的，
    //当usItemLength为0时，实际只有item头，这种情况也是合法的，接口文档里面有规定
    //在TLV消息里，对于长度为0的空字符串，长度L填1，值填 \0，对于空指针的字符，L填0，值不填。
    //L为0的时候，之前的逻辑有问题，strlen仍然会出错，这里用新的函数来实现

    if (0 == usItemLength)
    {
        DF_Log(LL_DEBUG, MSG_CLIENT_USER_LOG_ID011C, "The item lenth is 0.");
        MSGOBJ_SetItemStringSub_withLenth0(pMsgObj, uiRecordId, uiItemId, usType, v_pFunction, v_uiLine);
        return;
    }

    //结束符也算在消息字段的长度里面
    if (0 != *(szString + usItemLength - 1))
    {
        //防止结束符在长度范围的中间，对于网管消息，什么情况都有可能发生
        //例如消息内容如下:abc'\0'def，这种情况老的处理方式可以获取到abc，这里也要保持一致
        for (uiIdex = 0; uiIdex < usItemLength; uiIdex++)
        {
            if (0 == *(szString + uiIdex))
            {
                DF_Log(LL_DEBUG, MSG_CLIENT_USER_LOG_ID011D,
                    "There is a terminator at the middle of the input string, pos is (%d).", uiIdex);
                break;
            }
        }

        //说明整个长度范围内确实没有结束符
        if (uiIdex == usItemLength)
        {
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID011E,
                "The input string is not end with a terminator at (%u) line of function (%s) when setting item string, item type is (%u).",
                v_uiLine, v_pFunction, usType);
            MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
            return;
        }
    }

    MSGOBJ_SetItemStringSub(pMsgObj, uiRecordId, uiItemId, szString, usType, v_pFunction, v_uiLine);
    return;
}


void MSGOBJ_SetItemStringSub(void *pMsgObj, u32 uiRecordId,
                                u32 uiItemId, const char *szString, u16 usType,
                                const char *v_pFunction, u32 v_uiLine)
{
    void *pObjMem            = NULL;
    MSGOBJ_S *pObj           = pMsgObj;
    MSGOBJ_ITEM_S   *pItem   = NULL;
    MSGOBJ_RECORD_S *pRecord = NULL;
    s32 iRet                 = RET_ERR;
    u32 uiDesIndex           = 0;
    u16 usStrLength          = 0;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID011F, "The object is invalid which is input at (%u) line of function (%s) when setting item string.", v_uiLine, v_pFunction);
        return;
    }

    if (NULL == szString)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID004A, "The input string is NULL at (%u) line of function (%s) when setting item string.", v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    if ((uiRecordId >= pObj->uiRecordNum) || (strlen(szString) >= MSGOBJ_MAX_MEM_SIZE))
    {
        dump_stack();
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0120, "Parameter(input-record-id %u, input-item-id %u, obj-record-num %u, obj-item-num %u, string-length %d, line %u, FUNC %s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, strlen(szString), v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    iRet = MSGOBJ_GetInsertIndexByItemID(pObj, uiRecordId, uiItemId, &uiDesIndex);
    if (RET_ERR == iRet)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0121, "Parameter(input-record-id %u, input-item-id %u, "
               "obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    /* 字符串长度 + 结束符，strlen返回U32类型，内部记录为U16 */
    usStrLength = (u16)strlen(szString) + 1;

    pObjMem = MSGOBJ_GetMem(pObj, usStrLength);
    if (NULL == pObjMem)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID004C, "Fail to get memory at (%u) line of function (%s).", v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RET_ERR);
        return;
    }

    /* 这里给申请到的内存初始化，OM_strncpy_s函数在Windows下可能不会给末尾加0，导致字符串没有结束符 */
    (void)OM_memset_s(pObjMem, usStrLength, 0, usStrLength);
    /* 最后一个字节放'\0'结束符 */
    OM_strncpy_s(pObjMem, usStrLength, szString, usStrLength - 1);

    pItem = GET_ITEM_BY_ID(pMsgObj, uiRecordId, uiDesIndex);
    pItem->usType = usType;
    pItem->usCmo = uiItemId & MSGOBJ_ITEM_ID_MASK;
    pItem->Value.pData = pObjMem;

    pRecord = GET_RECORD_BY_ID(pMsgObj, uiRecordId);

    /* 如果该字段被重复设置，那么record长度要减去原来的长度 */
    if (0 != pItem->usLength)
    {
        pRecord->usLength -= (pItem->usLength + MSGOBJ_ITEM_HEAD_LEN);
    }

    pItem->usLength = usStrLength;

    /* 更新Record的长度，有效参数 + Item头长度 */
    pRecord->usLength += (usStrLength + MSGOBJ_ITEM_HEAD_LEN);

    return;
}


u16 MSGOBJ_JudgeUnsignedLength(u64 ullVal)
{
    /* MSGOBJ_SetItemUnsigned 子函数，参数合法性有保证，不再检查 */
    if (ullVal <= 0xFF)
    {
        return sizeof(u8);
    }
    else if (ullVal <= 0xFFFF)
    {
        return sizeof(u16);
    }
    else if (ullVal <= 0xFFFFFFFFULL)
    {
        return sizeof(u32);
    }

    return sizeof(u64);
}


void MSGOBJ_SetItemUnsignedSub(void *pMsgObj, u32 uiRecordId,
                                   u32 uiItemId, u64 ullVal, u32 uiValLen, u16 usType,
                                   const char *v_pFunction, u32 v_uiLine)
{
    s32 iRet               = RET_ERR;
    u32 uiDesIndex         = 0;
    MSGOBJ_S *pObj         = pMsgObj;
    BOOL bUnsignedItem     = TRUE;

    /* 这个参数是通过宏定义默认传入的，不会错 */
    bUnsignedItem = IS_UNSIGNED_ITEM_TYPE(usType);
    if (!bUnsignedItem)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID004D, "The set type(%u) is invalid which is "
               "input at (%u) line of function (%s) when setting item unsigned.",
               usType, v_uiLine, v_pFunction);
        return;
    }

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID004E, "The object is invalid which is input "
               "at (%u) line of function (%s) when setting item unsigned.", v_uiLine, v_pFunction);
        return;
    }

    if (uiRecordId >= pObj->uiRecordNum)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID004F, "Parameter(input-record-id %u, input-item-id %u, "
               "obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    iRet = MSGOBJ_GetInsertIndexByItemID(pObj, uiRecordId, uiItemId, &uiDesIndex);
    if (RET_ERR == iRet)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID00F7, "Parameter(input-record-id %u, input-item-id %u, "
               "obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    iRet = MSGOBJ_FillItemUnsigned(pObj, uiRecordId, uiItemId, uiDesIndex, ullVal,
                                       uiValLen, usType);
    if (iRet != RET_OK)
    {
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    return;
}

u16 MSGOBJ_JudgeSignedLength(s64 llVal)
{
    /* MSGOBJ_SetItemSigned 子函数，参数合法性有保证，不再检查 */
    if (IS_RANGE_OF_1_BYTE(llVal))
    {
        return sizeof(s8);
    }
    else if (IS_RANGE_OF_2_BYTE(llVal))
    {
        return sizeof(s16);
    }
    else if (IS_RANGE_OF_4_BYTE(llVal))
    {
        return sizeof(s32);
    }

    return sizeof(s64);
}


void MSGOBJ_SetItemSignedSub(void *pMsgObj, u32 uiRecordId,
                                u32 uiItemId, s64 llVal, u32 uiValLen,
                                const char *v_pFunction, u32 v_uiLine)
{
    MSGOBJ_S *pObj = pMsgObj;
    s32 iRet       = RET_ERR;
    u32 uiDesIndex = 0;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0051, "The object is invalid which is input at (%u) line of function (%s) when setting item signed.", v_uiLine, v_pFunction);
        return;
    }

    if (uiRecordId >= pObj->uiRecordNum)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0052, "Parameter(input-record-id %u, input-item-id %u, obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
                    uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    iRet = MSGOBJ_GetInsertIndexByItemID(pObj, uiRecordId, uiItemId, &uiDesIndex);
    if (RET_ERR == iRet)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID00F8, "Parameter(input-record-id %u, input-item-id %u, "
               "obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    iRet = MSGOBJ_FillItemSigned(pObj, uiRecordId, uiItemId, uiDesIndex, llVal,
                                 uiValLen, MSGOBJ_ITEM_TYPE_SIGNED);
    if (iRet != RET_OK)
    {
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    return;
}


void MSGOBJ_SetItemBlobSub(void *pMsgObj, u32 uiRecordId,
                            u32 uiItemId, const u8 *pData, u32 uiDataLen,
                            const char *v_pFunction, u32 v_uiLine)
{
    s32 iRet                 = RET_ERR;
    u32 uiDesIndex           = 0;
    void *pObjMem            = NULL;
    MSGOBJ_S *pObj           = pMsgObj;
    MSGOBJ_ITEM_S   *pItem   = NULL;
    MSGOBJ_RECORD_S *pRecord = NULL;
    u16 usDataLen            = (u16)uiDataLen;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0054, "The object is invalid which is input at (%u) line of function (%s) when setting item blob.", v_uiLine, v_pFunction);
        return;
    }

    if ((NULL == pData) || (0 == uiDataLen))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0055, "The input data is NULL or blob len is 0 when setting item blob at (%u) line of function (%s).",
            v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    if ((uiRecordId >= pObj->uiRecordNum) || (uiDataLen >= MSGOBJ_MAX_MEM_SIZE))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0056, "Parameter(input-record-id %u, input-item-id %u, obj-record-num %u, obj-item-num %u, blob-len %u) at (%u) line of function (%s) is invalid.",
                    uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, uiDataLen, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    iRet = MSGOBJ_GetInsertIndexByItemID(pObj, uiRecordId, uiItemId, &uiDesIndex);
    if (RET_ERR == iRet)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID00F9, "Parameter(input-record-id %u, input-item-id %u, "
               "obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    pObjMem = MSGOBJ_GetMem(pObj, usDataLen);
    if (NULL == pObjMem)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0057, "Fail to get memory when setting item blob at (%u) line of function (%s).", v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RET_ERR);
        return;
    }

    /* 拷贝到空闲内存 */
    OM_memcpy_s(pObjMem, usDataLen, pData, usDataLen);

    pItem = GET_ITEM_BY_ID(pMsgObj, uiRecordId, uiDesIndex);
    pItem->usType = MSGOBJ_ITEM_TYPE_BLOB;
    pItem->usCmo = uiItemId & MSGOBJ_ITEM_ID_MASK;

    pRecord = GET_RECORD_BY_ID(pMsgObj, uiRecordId);

    /* 如果该字段被重复设置，那么record长度要减去原来的长度 */
    if (0 != pItem->usLength)
    {
        pRecord->usLength -= (pItem->usLength + MSGOBJ_ITEM_HEAD_LEN);
    }

    pItem->usLength = usDataLen;
    pItem->Value.pData = pObjMem;

    /* 更新Record的长度，有效参数 + Item头长度 */
    pRecord->usLength += (usDataLen + MSGOBJ_ITEM_HEAD_LEN);

    return;
}


void MSGOBJ_GetRecordOpcodeSub(void *pMsgObj,
                                u32 uiRecordId, u64 *pullOpcode,
                                const char *v_pFunction, u32 v_uiLine)
{
    //lint -e774 Info 774: Boolean within 'if' always evaluates to False
    MSGOBJ_S *pObj = pMsgObj;
    MSGOBJ_RECORD_S *pRecord = NULL;
    BOOL bPrint = FALSE;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0058, "The object is invalid which is input at (%u) line of function (%s) when getting record opcode.", v_uiLine, v_pFunction);
        return;
    }

    if (NULL == pullOpcode)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0059, "Opcode pointer is NULL input at (%u) line of function (%s) when getting record opcode.", v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    if (uiRecordId >= pObj->uiRecordNum)
    {
        if (TRUE == bPrint)
        {
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID005A, "Parameter is invalid at (%u) line of function (%s), record id is (%u) but object record number is (%u).",
                        v_uiLine, v_pFunction, uiRecordId, pObj->uiRecordNum);

        }
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    pRecord = GET_RECORD_BY_ID(pMsgObj, uiRecordId);

    *pullOpcode = pRecord->ullOpCode;

    return;
    //lint +e774 Info 774: Boolean within 'if' always evaluates to False
}



void MSGOBJ_GetItemStringSub(void *pMsgObj, u32 uiRecordId,
                                u32 uiItemId, char **szString,
                                const char *v_pFunction, u32 v_uiLine)
{
    //lint -e774 Info 774: Boolean within 'if' always evaluates to False
    MSGOBJ_S *pObj       = pMsgObj;
    MSGOBJ_ITEM_S *pItem = NULL;
    s32 iRet             = RET_ERR;
    u32 uiItemIndex      = 0;
    BOOL bPrint          = FALSE;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID005B, "The object is invalid which is input at (%u) line of function (%s) when getting item string.", v_uiLine, v_pFunction);
        return;
    }

    if (NULL == szString)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID005C, "The input string is NULL which is input at (%u) line of function (%s) when getting item string.", v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    if (uiRecordId >= pObj->uiRecordNum)
    {
        if (TRUE == bPrint)
        {
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID005D, "Parameter(input-record-id %u, input-item-id %u, obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
                        uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        }
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    iRet = MSGOBJ_GetItemIndexByID(pObj, uiRecordId, uiItemId, &uiItemIndex);
    if (RET_ERR == iRet)
    {
        DF_Log(LL_WARN, MSG_CLIENT_USER_LOG_ID00FA, "Parameter(input-record-id %u, input-item-id %u, obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    pItem = GET_ITEM_BY_ID(pMsgObj, uiRecordId, uiItemIndex);
    if (!IS_STRING_ITEM_TYPE(pItem->usType))
    {
        if (TRUE == bPrint)
        {
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID005E, "Item(record %u, item %u) type (%u) is not right when getting item string at (%u) line of function (%s).",
                        uiRecordId, uiItemId, pItem->usType, v_uiLine, v_pFunction);
        }
        MSGOBJ_SetError(pObj, RETURN_MSG_CODE_ITEM_ERROR);
        return;
    }

    *szString = (char *)pItem->Value.pData;

    return;
    //lint +e774 Info 774: Boolean within 'if' always evaluates to False
}



void MSGOBJ_GetItemUnsignedSub(void *pMsgObj, u32 uiRecordId,
                                  u32 uiItemId, void *pvVal, u32 uiValLen,
                                  const char *v_pFunction, u32 v_uiLine)
{
    s32 iRet             = RET_ERR;
    u32 uiItemIndex      = 0;
    MSGOBJ_S *pObj       = pMsgObj;
    MSGOBJ_ITEM_S *pItem = NULL;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID005F, "The object is invalid which is input at (%u) line of function (%s) when getting item unsigned.",
            v_uiLine, v_pFunction);
        return;
    }

    if (NULL == pvVal)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0060, "The input value pointer is NULL which is input at (%u) line of function (%s) when getting item unsigned.",
            v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    if (uiRecordId >= pObj->uiRecordNum)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0061, "Parameter(input-record-id %u, input-item-id %u, obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    iRet = MSGOBJ_GetItemIndexByID(pObj, uiRecordId, uiItemId, &uiItemIndex);
    if (RET_ERR == iRet)
    {
        DF_Log(LL_WARN, MSG_CLIENT_USER_LOG_ID00FB, "Parameter(input-record-id %u, input-item-id %u, obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    pItem = GET_ITEM_BY_ID(pMsgObj, uiRecordId, uiItemIndex);
    if (!(IS_UNSIGNED_ITEM_TYPE(pItem->usType)))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0062, "Item(record %u, item %u) type (%u) at (%u) line of function (%s) is wrong.",
               uiRecordId, uiItemId, pItem->usType, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_MSG_CODE_ITEM_ERROR);
        return;
    }

    switch (uiValLen)
    {
        /* 转换为目标类型并写入数据 */
        case sizeof(u8):
        {
            *(u8 *)pvVal = (u8)(pItem->Value.ullLong);
            break;
        }
        case sizeof(u16):
        {
            *(u16 *)pvVal = (u16)(pItem->Value.ullLong);
            break;
        }
        case sizeof(u32):
        {
            *(u32 *)pvVal = (u32)(pItem->Value.ullLong);
            break;
        }
        case sizeof(u64):
        {
            *(u64 *)pvVal = pItem->Value.ullLong;
            break;
        }
        default:
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0063, "Parameter that value length (%u) at (%u) line of function (%s) is not legal.",
                    uiValLen, v_uiLine, v_pFunction);
            MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
            return;
    }

    return;
    //lint +e774 Info 774: Boolean within 'if' always evaluates to False
}



void MSGOBJ_GetItemSignedSub(void *pMsgObj, u32 uiRecordId,
                                u32 uiItemId, void *pvVal, u32 uiValLen,
                                const char *v_pFunction, u32 v_uiLine)
{
    //lint -e774 Info 774: Boolean within 'if' always evaluates to False
    MSGOBJ_S *pObj       = pMsgObj;
    MSGOBJ_ITEM_S *pItem = NULL;
    BOOL bPrint          = FALSE;
    s32 iRet             = RET_ERR;
    u32 uiItemIndex      = 0;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0064, "The object is invalid which is input at (%u) line of function (%s) when getting item signed.",
                        v_uiLine, v_pFunction);
        return;
    }

    if (NULL == pvVal)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0065, "The input value pointer is NULL when getting item signed at (%u) line of function (%s).",
                        v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    if (uiRecordId >= pObj->uiRecordNum)
    {
        if (TRUE == bPrint)
        {
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0066, "Parameter(input-record-id %u, input-item-id %u, obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
                        uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        }
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    iRet = MSGOBJ_GetItemIndexByID(pObj, uiRecordId, uiItemId, &uiItemIndex);
    if (RET_ERR == iRet)
    {
        DF_Log(LL_WARN, MSG_CLIENT_USER_LOG_ID00FC, "Parameter(input-record-id %u, input-item-id %u, obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    pItem = GET_ITEM_BY_ID(pMsgObj, uiRecordId, uiItemIndex);
    if (MSGOBJ_ITEM_TYPE_SIGNED != pItem->usType)
    {
        if (TRUE == bPrint)
        {
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0067, "Item(record %u, item %u) type (%u) is wrong when getting item signed at (%u) line of function (%s).",
                        uiRecordId, uiItemId, pItem->usType, v_uiLine, v_pFunction);
        }
        MSGOBJ_SetError(pObj, RETURN_MSG_CODE_ITEM_ERROR);
        return;
    }

    switch (uiValLen)
    {
        /* 转换为目标类型并写入数据 */
        case sizeof(s8):
        {
            *(s8 *)pvVal = (s8)(pItem->Value.llLong);
            break;
        }
        case sizeof(s16):
        {
            *(s16 *)pvVal = (s16)(pItem->Value.llLong);
            break;
        }
        case sizeof(s32):
        {
            *(s32 *)pvVal = (s32)(pItem->Value.llLong);
            break;
        }
        case sizeof(s64):
        {
            *(s64 *)pvVal = pItem->Value.llLong;
            break;
        }
        default:
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0068, "Parameter that value length (%u) is not legal when getting item signed at (%u) line of function (%s).",
                        uiValLen, v_uiLine, v_pFunction);
            MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
            return;
    }

    return;
    //lint +e774 Info 774: Boolean within 'if' always evaluates to False
}



void MSGOBJ_GetItemBlobSub(void *pMsgObj, u32 uiRecordId,
                              u32 uiItemId, u8 **pData, u32 *puiDataLen,
                              const char *v_pFunction, u32 v_uiLine)
{
    //lint -e774 Info 774: Boolean within 'if' always evaluates to False
    MSGOBJ_ITEM_S *pItem = NULL;
    MSGOBJ_S *pObj       = pMsgObj;
    BOOL bPrint          = FALSE;
    s32 iRet             = RET_ERR;
    u32 uiItemIndex      = 0;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0069, "The object is invalid which is input at (%u) line of function (%s) when getting item blob.",
                    v_uiLine, v_pFunction);
        return;
    }

    if ((NULL == pData) || (NULL == puiDataLen))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID006A, "The input data pointer or data-len pointer at (%u) line of function (%s) when getting item blob is NULL.",
                    v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    if (uiRecordId >= pObj->uiRecordNum)
    {
        if (TRUE == bPrint)
        {
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID006B, "Parameter(input-record-id %u, input-item-id %u, obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
                        uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        }
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    iRet = MSGOBJ_GetItemIndexByID(pObj, uiRecordId, uiItemId, &uiItemIndex);
    if (RET_ERR == iRet)
    {
        DF_Log(LL_WARN, MSG_CLIENT_USER_LOG_ID00FD, "Parameter(input-record-id %u, input-item-id %u, obj-record-num %u, obj-item-num %u) at (%u) line of function (%s) is invalid.",
               uiRecordId, uiItemId, pObj->uiRecordNum, pObj->uiItemNum, v_uiLine, v_pFunction);
        MSGOBJ_SetError(pObj, RETURN_PARAM_ERROR);
        return;
    }

    pItem = GET_ITEM_BY_ID(pMsgObj, uiRecordId, uiItemIndex);
    if (MSGOBJ_ITEM_TYPE_BLOB != pItem->usType)
    {
        if (TRUE == bPrint)
        {
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID006C, "Item(record %u, item %u) type (%u) is wrong when getting item blob at (%u) line of function (%s).",
                        uiRecordId, uiItemId, pItem->usType, v_uiLine, v_pFunction);
        }
        MSGOBJ_SetError(pObj, RETURN_MSG_CODE_ITEM_ERROR);
        return;
    }

    /* 内部记录为U16，输出参数为U32 */
    *puiDataLen = (u32)pItem->usLength;
    *pData = pItem->Value.pData;

    return;
    //lint +e774 Info 774: Boolean within 'if' always evaluates to False
}



u16 MSGOBJ_GetItemTypeSub(void * pMsgObj,
                              u32 uiRecordId, u32 uiItemId,
                              const char *v_pFunction, u32 v_uiLine)
{
    //lint -e774 Info 774: Boolean within 'if' always evaluates to False
    MSGOBJ_S *pObj       = pMsgObj;
    MSGOBJ_ITEM_S *pItem = NULL;
    BOOL bPrint          = FALSE;
    s32 iRet             = RET_ERR;
    u32 uiItemIndex      = 0;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID006D, "The object is invalid which is input at (%u) line of function (%s) when getting item type.", v_uiLine, v_pFunction);
        return MSGOBJ_ITEM_TYPE_INVALID;
    }

    if (uiRecordId >= pObj->uiRecordNum)
    {
        if (TRUE == bPrint)
        {
            OMM_PRINT_LIMIT_WITH_LEVEL(LL_ERROR, MSG_CLIENT_USER_LOG_ID006E, 60, 1,  "Param is error, record id:(%u), Obj record num:(%u), item id:(%u), Obj item num:(%u).",
                        uiRecordId, pObj->uiRecordNum, uiItemId, pObj->uiItemNum);
        }
        return MSGOBJ_ITEM_TYPE_INVALID;
    }

    iRet = MSGOBJ_GetItemIndexByID(pObj, uiRecordId, uiItemId, &uiItemIndex);
    if (RET_ERR == iRet)
    {
        return MSGOBJ_ITEM_TYPE_INVALID;
    }

    pItem = GET_ITEM_BY_ID(pMsgObj, uiRecordId, uiItemIndex);

    return pItem->usType;
    //lint +e774 Info 774: Boolean within 'if' always evaluates to False
}


u16 MSGOBJ_ItemTypeIsAvailable(void * pMsgObj,
                              u32 uiRecordId, u32 uiItemId)
{
    MSGOBJ_S *pObj = pMsgObj;
    MSGOBJ_ITEM_S *pItem = NULL;
    s32 iRet             = RET_ERR;
    u32 uiItemIndex      = 0;

    if (!OBJ_IS_VALID(pObj))
    {
        return FALSE;
    }

    if (uiRecordId >= pObj->uiRecordNum)
    {
        return FALSE;
    }

    iRet = MSGOBJ_GetItemIndexByID(pObj, uiRecordId, uiItemId, &uiItemIndex);
    if (RET_ERR == iRet)
    {
        return FALSE;
    }

    pItem = GET_ITEM_BY_ID(pObj, uiRecordId, uiItemIndex);
    if (MSGOBJ_ITEM_TYPE_INVALID == pItem->usType)
    {
        return FALSE;
    }

    return TRUE;
}


u32 MSGOBJ_GetItemNumSub(void *pMsgObj, const char *v_pFunction, u32 v_uiLine)
{
    MSGOBJ_S *pObj = pMsgObj;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID006F, "The object is invalid which is input at (%u) line of function (%s) when getting item number.", v_uiLine, v_pFunction);
        return MSGOBJ_INVALID_ITEM_NUM;
    }

    return pObj->uiItemNum;
}



void *MSGOBJ_CountAndCreatObj(const void *pMsg, u32 uiMsgLen,
                                  const char *pstrFunc, u32 uiLine,
                                  u64 v_ullCallerAddr)
{
    u32  uiCurRecIndex   = 0;
    u32  uiCurItemIndex  = 0;
    u32  uiRecNum        = 0;
    u32  uiMaxItemID     = 0;
    void *pObj           = NULL;
    MSGOBJ_RECORD_S *pRecord = (MSGOBJ_RECORD_S *)pMsg;
    MSGOBJ_ITEM_S *pItem     = (void *)(pRecord->aucItems);

    /* 本函数为MSGOBJ_Decode的子函数，参数合法性有保证，不再检查 */
    /* 解码msg取得obj的Recordnum和MaxItemId */
    while (uiCurRecIndex < uiMsgLen)
    {
        /* Record 的OpCode和Length不能均为0 */
        if ((0 == pRecord->ullOpCode) && (0 == pRecord->usLength))
        {
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0070, "The input opcode or record length is 0 when count and create object.");
            return NULL;
        }

        while (uiCurItemIndex < pRecord->usLength)
        {
            if ((u32)(pItem->usCmo) > uiMaxItemID)
            {
                uiMaxItemID = (u32)(pItem->usCmo);
            }
            uiCurItemIndex += (MSGOBJ_ITEM_HEAD_LEN + pItem->usLength);

            /* Item的长度大于Record */
            if (uiCurItemIndex > pRecord->usLength)
            {
                DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0071, "Item (%u) length (%u) is lager than record length (%u) at line (%u) of function (%s).", pItem->usCmo, uiCurItemIndex, pRecord->usLength, uiLine, pstrFunc);
                return NULL;
            }

            pItem = (void *)((char *)pItem + MSGOBJ_ITEM_HEAD_LEN + pItem->usLength);
        }

        /* 记录数增加 */
        uiRecNum++;

        uiCurRecIndex += pRecord->usLength + sizeof(MSGOBJ_RECORD_S);

        /* Record的长度大于消息 */
        if (uiCurRecIndex > uiMsgLen)
        {
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0072, "Record length (%u) is lager than message length (%u) at line (%u) of function (%s).", uiCurRecIndex, uiMsgLen, uiLine, pstrFunc);
            return NULL;
        }

        pRecord = (void *)((char *)pRecord + sizeof(MSGOBJ_RECORD_S) + pRecord->usLength);

        /* 清零从下一个Record继续 */
        uiCurItemIndex = 0;
        pItem = (void *)(pRecord->aucItems);
    }

    uiMaxItemID += 1;

    /* 根据RecordNum和MaxItemID创建Obj */
    pObj = MSGOBJ_CreateSub(uiRecNum, uiMaxItemID, pstrFunc,
                            uiLine, v_ullCallerAddr);

    return pObj;
}

u64 MSGOBJ_GetUnsignedData(MSGOBJ_ITEM_S *pItem, u32 uiLen)
{
    void *pTemp = &(pItem->Value);

    switch (uiLen)
    {
        /* 根据目标类型进行转换 */
        case sizeof(u8):
        {
            return *(u8 *)pTemp;
        }
        case sizeof(u16):
        {
            return *(u16 *)pTemp;
        }
        case sizeof(u32):
        {
            return *(u32 *)pTemp;
        }
        case sizeof(u64):
        {
            return pItem->Value.ullLong;
        }
        default:
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0073, "Parameter that value length (%u) is not legal when getting unsigned data.", uiLen);
            return 0;
    }
}


s64 MSGOBJ_GetSignedData(MSGOBJ_ITEM_S *pItem, u32 uiLen)
{
    void *pTemp = &(pItem->Value);


    switch (uiLen)
    {
        /* 根据目标类型进行转换 */
        case sizeof(s8):
        {
            return *(s8 *)pTemp;
        }
        case sizeof(s16):
        {
            return *(s16 *)pTemp;
        }
        case sizeof(s32):
        {
            return *(s32 *)pTemp;
        }
        case sizeof(s64):
        {
            return pItem->Value.llLong;
        }
        default:
            DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0074, "Parameter that value length (%u) is not legal when getting signed data.", uiLen);
            return 0;
    }
}



void MSGOBJ_RestoreDataToObj(const void *pMsg, u32 uiMsgLen, void *pMsgObj)
{
    u32 uiRecordId = 0;
    u32 uiCurItemIndex = 0;
    u32 uiCurRecIndex = 0;
    MSGOBJ_RECORD_S *pRecord = (MSGOBJ_RECORD_S *)pMsg;
    MSGOBJ_ITEM_S *pItem = (void *)(pRecord->aucItems);

    /* 本函数为MSGOBJ_Decode的子函数，参数合法性有保证，不再检查 */
    /* 设置Obj，从消息中取第一个Record和Item */
    while (uiCurRecIndex < uiMsgLen)
    {
        while (uiCurItemIndex < pRecord->usLength)
        {
            /* 根据Item类型进行设置，并转换参数为目标类型 */
            if (MSGOBJ_ITEM_TYPE_BLOB == pItem->usType)
            {
                MSGOBJ_SetItemBlob(pMsgObj, uiRecordId, pItem->usCmo,
                                   (u8 *)&(pItem->Value.ullLong), (u32)pItem->usLength);
            }
            else if (IS_STRING_ITEM_TYPE(pItem->usType))
            {
                MSGOBJ_SetItemStringSub_s(pMsgObj, uiRecordId, pItem->usCmo,
                                        (char *)&(pItem->Value.ullLong), pItem->usType, pItem->usLength,
                                        __FUNCTION__, __LINE__);
            }
            else if (IS_UNSIGNED_ITEM_TYPE(pItem->usType))
            {
                MSGOBJ_SetItemUnsignedSub(pMsgObj, uiRecordId, pItem->usCmo,
                                          MSGOBJ_GetUnsignedData(pItem,pItem->usLength),
                                          (u32)pItem->usLength, pItem->usType,
                                          __FUNCTION__, __LINE__);
            }
            else if (MSGOBJ_ITEM_TYPE_SIGNED == pItem->usType)
            {
                MSGOBJ_SetItemSigned(pMsgObj, uiRecordId, pItem->usCmo,
                                     MSGOBJ_GetSignedData(pItem, pItem->usLength), (u32)pItem->usLength);
            }
            else
            {
                 DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0075, "Item type (%u) is wrong when restore data to object.", pItem->usType);
            }

            uiCurItemIndex += (MSGOBJ_ITEM_HEAD_LEN + pItem->usLength);
            pItem = (void *)((char *)pItem + MSGOBJ_ITEM_HEAD_LEN + pItem->usLength);
        }

        /* 填充Opcode */
        MSGOBJ_SetRecordOpcode(pMsgObj, uiRecordId, pRecord->ullOpCode);

        /* 记录数增加，恢复下一个记录数据 */
        uiRecordId++;
        uiCurRecIndex += pRecord->usLength + sizeof(MSGOBJ_RECORD_S);
        pRecord = (void *)((char *)pRecord + sizeof(MSGOBJ_RECORD_S) + pRecord->usLength);

        /* Item索引清零从下一个Record继续 */
        uiCurItemIndex = 0;
        pItem = (void *)(pRecord->aucItems);  /* item数组地址转换为结构指针 */
    }
    /* 记录Obj编码后长度 */
    ((MSGOBJ_S *)pMsgObj)->uiMsgLength = uiCurRecIndex;
}



void *MSGOBJ_DecodeSub(const void *pMsg,
                           u32 uiMsgLen,
                           const char *v_pFunction,
                           u32 v_uiLine)
{
    void *pObj = NULL;

    if ((NULL == pMsg) || (0 == uiMsgLen))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0076, "The message is invalid or message length is invalid which is input at (%u) line of function (%s) when decoding message.", v_uiLine, v_pFunction);
        return NULL;
    }

    /* 计算RecordNum和ItemID，创建Obj */
    pObj = MSGOBJ_CountAndCreatObj(pMsg, uiMsgLen, v_pFunction, v_uiLine, MEM_FUN_CALLER);
    if (NULL == pObj)
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0077, "Fail to create object which is input at (%u) line of function (%s) when decoding message.", v_uiLine, v_pFunction);
        return NULL;
    }

    /* 恢复数据到Obj */
    MSGOBJ_RestoreDataToObj(pMsg, uiMsgLen, pObj);

    return pObj;
}



void MSGOBJ_DestroySub(void *pMsgObj, const char *v_pFunction, u32 v_uiLine)
{
    u32 uiMemIndex;
    MSGOBJ_S *pObj = pMsgObj;

    if (!OBJ_IS_VALID(pObj))
    {
        DF_Log(LL_ERROR, MSG_CLIENT_USER_LOG_ID0078, "The object is invalid which is input at (%u) line of function (%s) when destroying message.", v_uiLine, v_pFunction);
        return;
    }

    /* 遍历数组释放内存块 */
    for (uiMemIndex = 0; uiMemIndex <= pObj->usMemIndex; uiMemIndex++)
    {
        if (NULL != pObj->apMem[uiMemIndex])
        {
            OM_MemFree(pObj->apMem[uiMemIndex]);
        }
    }

    OM_MemFree(pMsgObj);
}
```