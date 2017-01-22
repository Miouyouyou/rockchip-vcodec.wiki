```c

JPEGD_REG_NUM = 159
VPUClientSendReg(vpu_socket, p_regs, JPEGD_REG_NUM)

// Init
    reg->reg50_dec_ctrl.sw_dec_out_tiled_e = 0;
    reg->reg50_dec_ctrl.sw_dec_scmd_dis = DEC_RK70_SCMD_DISABLE;
    reg->reg50_dec_ctrl.sw_dec_latency = DEC_RK70_LATENCY_COMPENSATION;

    reg->reg54_endian.sw_dec_in_endian = DEC_RK70_BIG_ENDIAN;
    reg->reg54_endian.sw_dec_out_endian = DEC_RK70_LITTLE_ENDIAN;
    reg->reg54_endian.sw_dec_strendian_e = DEC_RK70_LITTLE_ENDIAN;
    reg->reg54_endian.sw_dec_outswap32_e = DEC_RK70_LITTLE_ENDIAN;
    reg->reg54_endian.sw_dec_inswap32_e = 1;
    reg->reg54_endian.sw_dec_strswap32_e = 1;

    reg->reg55_Interrupt.sw_dec_irq_dis = 0;

    reg->reg56_axi_ctrl.sw_dec_axi_rn_id = 0xff;
    reg->reg56_axi_ctrl.sw_dec_axi_wr_id = 0;
    reg->reg56_axi_ctrl.sw_dec_max_burst = DEC_RK70_BUS_BURST_LENGTH_16;
    reg->reg56_axi_ctrl.sw_dec_data_disc_e = DEC_RK70_DATA_DISCARD_ENABLE;

    reg->reg57_enable_ctrl.sw_dec_timeout_e = 1;
    reg->reg57_enable_ctrl.sw_dec_clk_gate_e = 1;

// Config
    reg->reg50_dec_ctrl.sw_filtering_dis = 1;

    reg->reg53_dec_mode = JPEG_RK70_MODE_JPEG;

    reg->reg57_enable_ctrl.sw_dec_out_dis = 0;
    reg->reg57_enable_ctrl.sw_rlc_mode_e = pSyntax->info.rlcMode;

    reg->reg120.sw_pic_mb_h_ext = ((((pSyntax->info.Y) >> (4)) & 0x700) >> 8);
    reg->reg120.sw_pic_mb_w_ext = ((((pSyntax->info.X) >> (4)) & 0xE00) >> 9);
    reg->reg120.sw_pic_mb_width = ((pSyntax->info.X) >> (4)) & 0x1FF;
    reg->reg120.sw_pic_mb_hight_p = ((pSyntax->info.Y) >> (4)) & 0x0FF;

    reg->reg121.sw_pjpeg_fildown_e = pSyntax->info.fillBottom;
    reg->reg121.sw_pjpeg_ss = pSyntax->scan.Ss; /* Set spectral selection start coefficient */
    reg->reg121.sw_pjpeg_se = pSyntax->scan.Se; /* Set spectral selection end coefficient */
    reg->reg121.sw_pjpeg_ah = pSyntax->scan.Ah; /* Set the point transform used in the preceding scan */
    reg->reg121.sw_pjpeg_al = pSyntax->scan.Al; /* Set the point transform value */

    reg->reg122.sw_jpeg_qtables = pSyntax->info.amountOfQTables;
    reg->reg122.sw_jpeg_mode = pSyntax->info.yCbCrMode;
    reg->reg122.sw_jpeg_filright_e = pSyntax->info.fillRight;

    reg->reg148.sw_slice_h = pSyntax->info.sliceHeight;
  
    if (JPEGDEC_BASELINE) {
        /* write "length amounts" */
        JPEGD_VERBOSE_LOG("Write VLC length amounts to register\n");
        // Variable Length Codes TABLES
        /* this trick is done because hw always wants luma table as ac hw table 1 */
				if (JPG_SCN->Ta[0] == 0) {
						pTable1 = &(JPG_VLC->acTable0);
						pTable2 = &(JPG_VLC->acTable1);
				} else {
						pTable1 = &(JPG_VLC->acTable1);
						pTable2 = &(JPG_VLC->acTable0);
				}

				JPEGD_ASSERT(pTable1);
				JPEGD_ASSERT(pTable2);

				/* write AC table 1 (luma) */
				reg->reg134.sw_ac1_code1_cnt = pTable1->bits[0];
				reg->reg134.sw_ac1_code2_cnt = pTable1->bits[1];
				reg->reg134.sw_ac1_code3_cnt = pTable1->bits[2];
				reg->reg134.sw_ac1_code4_cnt = pTable1->bits[3];
				reg->reg134.sw_ac1_code5_cnt = pTable1->bits[4];
				reg->reg134.sw_ac1_code6_cnt = pTable1->bits[5];

				reg->reg135.sw_ac1_code7_cnt = pTable1->bits[6];
				reg->reg135.sw_ac1_code8_cnt = pTable1->bits[7];
				reg->reg135.sw_ac1_code9_cnt = pTable1->bits[8];
				reg->reg135.sw_ac1_code10_cnt = pTable1->bits[9];

				reg->reg136.sw_ac1_code11_cnt = pTable1->bits[10];
				reg->reg136.sw_ac1_code12_cnt = pTable1->bits[11];
				reg->reg136.sw_ac1_code13_cnt = pTable1->bits[12];
				reg->reg136.sw_ac1_code14_cnt = pTable1->bits[13];

				reg->reg137.sw_ac1_code15_cnt = pTable1->bits[14];
				reg->reg137.sw_ac1_code16_cnt = pTable1->bits[15];

				/* table AC2 (the not-luma table) */
				reg->reg137.sw_ac2_code1_cnt = pTable2->bits[0];
				reg->reg137.sw_ac2_code2_cnt = pTable2->bits[1];
				reg->reg137.sw_ac2_code3_cnt = pTable2->bits[2];
				reg->reg137.sw_ac2_code4_cnt = pTable2->bits[3];

				reg->reg138.sw_ac2_code5_cnt = pTable2->bits[4];
				reg->reg138.sw_ac2_code6_cnt = pTable2->bits[5];
				reg->reg138.sw_ac2_code7_cnt = pTable2->bits[6];
				reg->reg138.sw_ac2_code8_cnt = pTable2->bits[7];

				reg->reg139.sw_ac2_code9_cnt = pTable2->bits[8];
				reg->reg139.sw_ac2_code10_cnt = pTable2->bits[9];
				reg->reg139.sw_ac2_code11_cnt = pTable2->bits[10];
				reg->reg139.sw_ac2_code12_cnt = pTable2->bits[11];

				reg->reg140.sw_ac2_code13_cnt = pTable2->bits[12];
				reg->reg140.sw_ac2_code14_cnt = pTable2->bits[13];
				reg->reg140.sw_ac2_code15_cnt = pTable2->bits[14];
				reg->reg140.sw_ac2_code16_cnt = pTable2->bits[15];

				if (JPG_SCN->Td[0] == 0) {
						pTable1 = &(JPG_VLC->dcTable0);
						pTable2 = &(JPG_VLC->dcTable1);
				} else {
						pTable1 = &(JPG_VLC->dcTable1);
						pTable2 = &(JPG_VLC->dcTable0);
				}

				JPEGD_ASSERT(pTable1);
				JPEGD_ASSERT(pTable2);

				/* write DC table 1 (luma) */
				reg->reg141.sw_dc1_code1_cnt = pTable1->bits[0];
				reg->reg141.sw_dc1_code2_cnt = pTable1->bits[1];
				reg->reg141.sw_dc1_code3_cnt = pTable1->bits[2];
				reg->reg141.sw_dc1_code4_cnt = pTable1->bits[3];
				reg->reg141.sw_dc1_code5_cnt = pTable1->bits[4];
				reg->reg141.sw_dc1_code6_cnt = pTable1->bits[5];
				reg->reg141.sw_dc1_code7_cnt = pTable1->bits[6];
				reg->reg141.sw_dc1_code8_cnt = pTable1->bits[7];

				reg->reg142.sw_dc1_code9_cnt = pTable1->bits[8];
				reg->reg142.sw_dc1_code10_cnt = pTable1->bits[9];
				reg->reg142.sw_dc1_code11_cnt = pTable1->bits[10];
				reg->reg142.sw_dc1_code12_cnt = pTable1->bits[11];
				reg->reg142.sw_dc1_code13_cnt = pTable1->bits[12];
				reg->reg142.sw_dc1_code14_cnt = pTable1->bits[13];
				reg->reg142.sw_dc1_code15_cnt = pTable1->bits[14];
				reg->reg142.sw_dc1_code16_cnt = pTable1->bits[15];

				/* table DC2 (the not-luma table) */
				reg->reg143.sw_dc2_code1_cnt = pTable2->bits[0];
				reg->reg143.sw_dc2_code2_cnt = pTable2->bits[1];
				reg->reg143.sw_dc2_code3_cnt = pTable2->bits[2];
				reg->reg143.sw_dc2_code4_cnt = pTable2->bits[3];
				reg->reg143.sw_dc2_code5_cnt = pTable2->bits[4];
				reg->reg143.sw_dc2_code6_cnt = pTable2->bits[5];
				reg->reg143.sw_dc2_code7_cnt = pTable2->bits[6];
				reg->reg143.sw_dc2_code8_cnt = pTable2->bits[7];

				reg->reg144.sw_dc2_code9_cnt = pTable2->bits[8];
				reg->reg144.sw_dc2_code10_cnt = pTable2->bits[9];
				reg->reg144.sw_dc2_code11_cnt = pTable2->bits[10];
				reg->reg144.sw_dc2_code12_cnt = pTable2->bits[11];
				reg->reg144.sw_dc2_code13_cnt = pTable2->bits[12];
				reg->reg144.sw_dc2_code14_cnt = pTable2->bits[13];
				reg->reg144.sw_dc2_code15_cnt = pTable2->bits[14];
				reg->reg144.sw_dc2_code16_cnt = pTable2->bits[15];
        // End of VLC tables
        /* Create AC/DC/QP tables for HW */
        JPEGD_VERBOSE_LOG("Write AC,DC,QP tables to base\n");
        jpegd_write_tables(pSyntax, pCtx);
    } else if (pSyntax->info.operationType == JPEGDEC_NONINTERLEAVED) {
        JPEGD_INFO_LOG("JPEGDEC_NONINTERLEAVED");
    } else {
        JPEGD_INFO_LOG("other operation type");
    }

    ScanInfo         *JPG_SCN = &pSyntax->scan;
    JpegRegSet *reg = &(pCtx->regs);

    /* this trick is done because hw always wants luma table as ac hw table 1 */
    if (JPG_SCN->Ta[0] == 0) {
        reg->reg122.sw_cr_ac_vlctable = JPG_SCN->Ta[2];
        reg->reg122.sw_cb_ac_vlctable = JPG_SCN->Ta[1];
    } else {
        if (JPG_SCN->Ta[0] == JPG_SCN->Ta[1])
            reg->reg122.sw_cb_ac_vlctable = 0;
        else
            reg->reg122.sw_cb_ac_vlctable = 1;

        if (JPG_SCN->Ta[0] == JPG_SCN->Ta[2])
            reg->reg122.sw_cr_ac_vlctable = 0;
        else
            reg->reg122.sw_cr_ac_vlctable = 1;
    }

    // Select chroma table
		reg->reg122.sw_cr_dc_vlctable3 = 0;
		reg->reg122.sw_cb_dc_vlctable3 = 0;
    // progressive unsupported ?
    reg->reg57_enable_ctrl.sw_pjpeg_e = (is_jpegdec_progressive)
    if (!is_jpegdec_progressive) {
      JPEGD_INFO_LOG("NON_PROGRESSIVE");
			if (JPG_SCN->Td[0] == 0) {
					reg->reg122.sw_cr_dc_vlctable = JPG_SCN->Td[2];
					reg->reg122.sw_cb_dc_vlctable = JPG_SCN->Td[1];
			} else {
					if (JPG_SCN->Td[0] == JPG_SCN->Td[1])
							reg->reg122.sw_cb_dc_vlctable = 0;
					else
							reg->reg122.sw_cb_dc_vlctable = 1;

					if (JPG_SCN->Td[0] == JPG_SCN->Td[2])
							reg->reg122.sw_cr_dc_vlctable = 0;
					else
							reg->reg122.sw_cr_dc_vlctable = 1;
			}
    }
    
    reg->reg61_qtable_base = mpp_buffer_get_fd(pCtx->pTableBase);
    
    // Set stream params
    static void jpegd_set_stream_params(JpegSyntaxParam *pSyntax, JpegHalContext *pCtx)
{
    FUN_TEST("Enter");
    StreamStorage *JPG_STR = &pSyntax->stream;
    JpegRegSet *reg = &(pCtx->regs);

    RK_U32 addrTmp = 0;
    RK_U32 amountOfStream = 0;

    JPEGD_INFO_LOG("read %d bits\n", JPG_STR->readBits);
    JPEGD_INFO_LOG("read %d bytes\n", JPG_STR->readBits / 8);
    JPEGD_INFO_LOG("Stream physical address start: 0x%08x\n", JPG_STR->streamBus);
    JPEGD_INFO_LOG("Stream virtual address start: %p\n", JPG_STR->pStartOfStream);

    /* calculate and set stream start address to hw */
    addrTmp = (((RK_U32) JPG_STR->pStartOfStream & 0x3) +
               (RK_U32) (JPG_STR->pCurrPos - JPG_STR->pStartOfStream)) & (~7);

    JPEGD_INFO_LOG("pStartOfStream data: 0x%x, 0x%x, 0x%x, 0x%x", JPG_STR->pStartOfStream[JPG_STR->streamLength - 4],
                   JPG_STR->pStartOfStream[JPG_STR->streamLength - 3],
                   JPG_STR->pStartOfStream[JPG_STR->streamLength - 2],
                   JPG_STR->pStartOfStream[JPG_STR->streamLength - 1]);

    if (VPUClientGetIOMMUStatus() <= 0) {
        reg->reg64_rlc_vlc_base = JPG_STR->streamBus + addrTmp;
    } else {
        reg->reg64_rlc_vlc_base = JPG_STR->streamBus | (addrTmp << 10);
    }
    JPEGD_INFO_LOG("reg64_rlc_vlc_base: 0x%08x\n", reg->reg64_rlc_vlc_base);

    /* calculate and set stream start bit to hw */

    /* change current pos to bus address style */
    /* remove three lowest bits and add the difference to bitPosInWord */
    /* used as bit pos in word not as bit pos in byte actually... */
    switch ((RK_U32) JPG_STR->pCurrPos & (7)) {
    case 0:
        break;
    case 1:
        JPG_STR->bitPosInByte += 8;
        break;
    case 2:
        JPG_STR->bitPosInByte += 16;
        break;
    case 3:
        JPG_STR->bitPosInByte += 24;
        break;
    case 4:
        JPG_STR->bitPosInByte += 32;
        break;
    case 5:
        JPG_STR->bitPosInByte += 40;
        break;
    case 6:
        JPG_STR->bitPosInByte += 48;
        break;
    case 7:
        JPG_STR->bitPosInByte += 56;
        break;
    default:
        JPEGD_ASSERT(0);
        break;
    }

    reg->reg122.sw_strm_start_bit = JPG_STR->bitPosInByte;

    /* set up stream length for HW.
     * length = size of original buffer - stream we already decoded in SW */
    JPG_STR->pCurrPos = (RK_U8 *) ((RK_U32) JPG_STR->pCurrPos & (~7));

    if (pSyntax->info.inputStreaming) {
        JPEGD_VERBOSE_LOG("inputStreaming-1, inputBufferLen:%d", pSyntax->info.inputBufferLen);
        amountOfStream = (pSyntax->info.inputBufferLen -
                          (RK_U32) (JPG_STR->pCurrPos - JPG_STR->pStartOfStream));

        reg->reg51_stream_info.sw_stream_len = amountOfStream;
        pSyntax->info.streamEnd = 1;
    } else {
        JPEGD_VERBOSE_LOG("inputStreaming-2");
        amountOfStream = (JPG_STR->streamLength -
                          (RK_U32) (JPG_STR->pCurrPos - JPG_STR->pStartOfStream));

        reg->reg51_stream_info.sw_stream_len = amountOfStream;

        /* because no input streaming, frame should be ready during decoding this buffer */
        pSyntax->info.streamEnd = 1;
    }

    reg->reg122.sw_jpeg_stream_all = pSyntax->info.streamEnd;

    JPEGD_INFO_LOG("streamLength: %d\n", JPG_STR->streamLength);
    JPEGD_INFO_LOG("pCurrPos: %p\n", JPG_STR->pCurrPos);
    JPEGD_INFO_LOG("pStartOfStream: %p\n", JPG_STR->pStartOfStream);
    JPEGD_INFO_LOG("bitPosInByte: 0x%08x\n", JPG_STR->bitPosInByte);

    FUN_TEST("Exit");
    return;
}
    if (pSyntax->frame.Ri) {
        reg->reg122.sw_sync_marker_e = 1;
        reg->reg123.sw_pjpeg_rest_freq = pSyntax->frame.Ri;
    } else {
        reg->reg122.sw_sync_marker_e = 0;
    }
    
        if (pSyntax->frame.Ri) {
        reg->reg122.sw_sync_marker_e = 1;
        reg->reg123.sw_pjpeg_rest_freq = pSyntax->frame.Ri;
    } else {
        reg->reg122.sw_sync_marker_e = 0;
    }

    /* PP depending register writes */
    if (pSyntax->ppInstance != NULL && pSyntax->ppControl.usePipeline) {
        JPEGD_INFO_LOG("ppInstance is not NULL!");
        reg->reg57_enable_ctrl.sw_dec_out_dis = 1;

        /* set output to zero, because of pp */
        /* Luminance output */
        reg->reg63_dec_out_base = 0;

        /* Chrominance output */
        if (pSyntax->image.sizeChroma) {
            reg->reg131_jpg_ch_out_base = 0;
        }

        if (pSyntax->info.sliceStartCount == JPEGDEC_SLICE_START_VALUE) {
            /* Enable pp */
        }

        pSyntax->info.pipeline = 1;
    } else {
        JPEGD_INFO_LOG("ppInstance is NULL!");

        if (pSyntax->info.operationType == JPEGDEC_BASELINE) {
            /* Luminance output */
            JPEGD_INFO_LOG("INTERNAL: Set LUMA OUTPUT data base address\n");
            JPEGD_INFO_LOG("Luma virtual: %p, phy_addr: %x\n", pSyntax->asicBuff.outLumaBuffer.vir_addr,
                           pSyntax->asicBuff.outLumaBuffer.phy_addr);
            reg->reg63_dec_out_base = pSyntax->asicBuff.outLumaBuffer.phy_addr;

            /* Chrominance output */
            if (pSyntax->image.sizeChroma) {
                JPEGD_INFO_LOG("INTERNAL: Set CHROMA OUTPUT data base address\n");
                JPEGD_INFO_LOG("Chroma virtual: %p, phy_addr: %x\n", pSyntax->asicBuff.outChromaBuffer.vir_addr,
                               pSyntax->asicBuff.outChromaBuffer.phy_addr);
                reg->reg131_jpg_ch_out_base = pSyntax->asicBuff.outChromaBuffer.phy_addr;
            }
        } else {
            JPEGD_INFO_LOG("NON_JPEGDEC_BASELINE");
        }

        pSyntax->info.pipeline = 0;
    }

    pSyntax->info.sliceStartCount = 1;
    //pSyntax->asicRunning = 1;

    /* Enable jpeg mode and set slice mode */
    JPEGD_VERBOSE_LOG("Enable jpeg\n");
    reg->reg57_enable_ctrl.sw_dec_e = 1;

    FUN_TEST("Exit");
    return MPP_OK;

// -- End Config
// default vlc

JpegDecRet jpegd_default_huffman_tables(JpegParserContext *ctx)
{
    FUN_TEST("Enter");
    JpegParserContext *pCtx = ctx;
    if (NULL == pCtx) {
        JPEGD_ERROR_LOG("NULL pointer");
        return MPP_ERR_NULL_PTR;
    }
    JpegSyntaxParam *pSyntax = pCtx->pSyntax;

    /* Set up the standard Huffman tables (cf. JPEG standard section K.3) */
    /* IMPORTANT: these are only valid for 8-bit data precision! */
    uint8_t ff_mjpeg_bits_dc_luminance[17] =
    { /* 0-base */ 0, 0, 1, 5, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0 };
    uint8_t ff_mjpeg_val_dc[12] =       //luminance and chrominance all use it
    { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11 };

    uint8_t ff_mjpeg_bits_dc_chrominance[17] =
    { /* 0-base */ 0, 0, 3, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0 };

    uint8_t ff_mjpeg_bits_ac_luminance[17] =
    { /* 0-base */ 0, 0, 2, 1, 3, 3, 2, 4, 3, 5, 5, 4, 4, 0, 0, 1, 0x7d };
    uint8_t ff_mjpeg_val_ac_luminance[] = {
        0x01, 0x02, 0x03, 0x00, 0x04, 0x11, 0x05, 0x12,
        0x21, 0x31, 0x41, 0x06, 0x13, 0x51, 0x61, 0x07,
        0x22, 0x71, 0x14, 0x32, 0x81, 0x91, 0xa1, 0x08,
        0x23, 0x42, 0xb1, 0xc1, 0x15, 0x52, 0xd1, 0xf0,
        0x24, 0x33, 0x62, 0x72, 0x82, 0x09, 0x0a, 0x16,
        0x17, 0x18, 0x19, 0x1a, 0x25, 0x26, 0x27, 0x28,
        0x29, 0x2a, 0x34, 0x35, 0x36, 0x37, 0x38, 0x39,
        0x3a, 0x43, 0x44, 0x45, 0x46, 0x47, 0x48, 0x49,
        0x4a, 0x53, 0x54, 0x55, 0x56, 0x57, 0x58, 0x59,
        0x5a, 0x63, 0x64, 0x65, 0x66, 0x67, 0x68, 0x69,
        0x6a, 0x73, 0x74, 0x75, 0x76, 0x77, 0x78, 0x79,
        0x7a, 0x83, 0x84, 0x85, 0x86, 0x87, 0x88, 0x89,
        0x8a, 0x92, 0x93, 0x94, 0x95, 0x96, 0x97, 0x98,
        0x99, 0x9a, 0xa2, 0xa3, 0xa4, 0xa5, 0xa6, 0xa7,
        0xa8, 0xa9, 0xaa, 0xb2, 0xb3, 0xb4, 0xb5, 0xb6,
        0xb7, 0xb8, 0xb9, 0xba, 0xc2, 0xc3, 0xc4, 0xc5,
        0xc6, 0xc7, 0xc8, 0xc9, 0xca, 0xd2, 0xd3, 0xd4,
        0xd5, 0xd6, 0xd7, 0xd8, 0xd9, 0xda, 0xe1, 0xe2,
        0xe3, 0xe4, 0xe5, 0xe6, 0xe7, 0xe8, 0xe9, 0xea,
        0xf1, 0xf2, 0xf3, 0xf4, 0xf5, 0xf6, 0xf7, 0xf8,
        0xf9, 0xfa
    };

    uint8_t ff_mjpeg_bits_ac_chrominance[17] =
    { /* 0-base */ 0, 0, 2, 1, 2, 4, 4, 3, 4, 7, 5, 4, 4, 0, 1, 2, 0x77 };

    uint8_t ff_mjpeg_val_ac_chrominance[] = {
        0x00, 0x01, 0x02, 0x03, 0x11, 0x04, 0x05, 0x21,
        0x31, 0x06, 0x12, 0x41, 0x51, 0x07, 0x61, 0x71,
        0x13, 0x22, 0x32, 0x81, 0x08, 0x14, 0x42, 0x91,
        0xa1, 0xb1, 0xc1, 0x09, 0x23, 0x33, 0x52, 0xf0,
        0x15, 0x62, 0x72, 0xd1, 0x0a, 0x16, 0x24, 0x34,
        0xe1, 0x25, 0xf1, 0x17, 0x18, 0x19, 0x1a, 0x26,
        0x27, 0x28, 0x29, 0x2a, 0x35, 0x36, 0x37, 0x38,
        0x39, 0x3a, 0x43, 0x44, 0x45, 0x46, 0x47, 0x48,
        0x49, 0x4a, 0x53, 0x54, 0x55, 0x56, 0x57, 0x58,
        0x59, 0x5a, 0x63, 0x64, 0x65, 0x66, 0x67, 0x68,
        0x69, 0x6a, 0x73, 0x74, 0x75, 0x76, 0x77, 0x78,
        0x79, 0x7a, 0x82, 0x83, 0x84, 0x85, 0x86, 0x87,
        0x88, 0x89, 0x8a, 0x92, 0x93, 0x94, 0x95, 0x96,
        0x97, 0x98, 0x99, 0x9a, 0xa2, 0xa3, 0xa4, 0xa5,
        0xa6, 0xa7, 0xa8, 0xa9, 0xaa, 0xb2, 0xb3, 0xb4,
        0xb5, 0xb6, 0xb7, 0xb8, 0xb9, 0xba, 0xc2, 0xc3,
        0xc4, 0xc5, 0xc6, 0xc7, 0xc8, 0xc9, 0xca, 0xd2,
        0xd3, 0xd4, 0xd5, 0xd6, 0xd7, 0xd8, 0xd9, 0xda,
        0xe2, 0xe3, 0xe4, 0xe5, 0xe6, 0xe7, 0xe8, 0xe9,
        0xea, 0xf2, 0xf3, 0xf4, 0xf5, 0xf6, 0xf7, 0xf8,
        0xf9, 0xfa
    };

    RK_U32 i, len, tmp, k;
    RK_S32 j;
    uint8_t *bitstable[4] = {ff_mjpeg_bits_dc_luminance, ff_mjpeg_bits_ac_luminance, ff_mjpeg_bits_dc_chrominance, ff_mjpeg_bits_ac_chrominance};
    uint8_t *valtable[4] = {ff_mjpeg_val_dc, ff_mjpeg_val_ac_luminance, ff_mjpeg_val_dc, ff_mjpeg_val_ac_chrominance};
    uint8_t *bitstmp;
    uint8_t *valtmp;

    for (k = 0; k < 4; k++) {
        bitstmp = bitstable[k];
        valtmp = valtable[k];

        if (k == 0)
            pSyntax->vlc.table = &(pSyntax->vlc.dcTable0);
        else if (k == 1)
            pSyntax->vlc.table = &(pSyntax->vlc.acTable0);
        else if (k == 2)
            pSyntax->vlc.table = &(pSyntax->vlc.dcTable1);
        else
            pSyntax->vlc.table = &(pSyntax->vlc.acTable1);

        tmp = 0;
        /* read in the values of list BITS */
        for (i = 0; i < 16; i++) {
            tmp += pSyntax->vlc.table->bits[i] = bitstmp[i + 1];
            len++;
        }
        /* allocate memory for HUFFVALs */
        if (pSyntax->vlc.table->vals != NULL) {
            /* free previously reserved table */
            mpp_free(pSyntax->vlc.table->vals);
        }

        pSyntax->vlc.table->vals = (RK_U32 *) mpp_calloc(RK_U32, tmp);

        /* set the table length */
        pSyntax->vlc.table->tableLength = tmp;
        /* read in the HUFFVALs */
        for (i = 0; i < tmp; i++) {
            pSyntax->vlc.table->vals[i] = valtmp[i];
            len++;
        }
        /* first and last lengths */
        for (i = 0; i < 16; i++) {
            if (pSyntax->vlc.table->bits[i] != 0) {
                pSyntax->vlc.table->start = i;
                break;
            }
        }
        for (j = 15; j >= 0; j--) {
            if (pSyntax->vlc.table->bits[j] != 0) {
                pSyntax->vlc.table->last = ((RK_U32) j + 1);
                break;
            }
        }
    }

    FUN_TEST("Exit");
    return MPP_OK;
}

//----

#define DEC_RK70_BUS_BURST_LENGTH_UNDEFINED        0
#define DEC_RK70_BUS_BURST_LENGTH_4                4
#define DEC_RK70_BUS_BURST_LENGTH_8                8
#define DEC_RK70_BUS_BURST_LENGTH_16               16

#define DEC_RK70_ASIC_SERVICE_PRIORITY_DEFAULT      0
#define DEC_RK70_ASIC_SERVICE_PRIORITY_WR_1         1
#define DEC_RK70_ASIC_SERVICE_PRIORITY_WR_2         2
#define DEC_RK70_ASIC_SERVICE_PRIORITY_RD_1         3
#define DEC_RK70_ASIC_SERVICE_PRIORITY_RD_2         4

#define DEC_RK70_OUTPUT_FORMAT_RASTER_SCAN          0
#define DEC_RK70_OUTPUT_FORMAT_TILED                1

#define DEC_RK70_SCMD_DISABLE           (0)
#define DEC_RK70_LATENCY_COMPENSATION     0
#define DEC_RK70_DATA_DISCARD_ENABLE      0

#define JPEGDEC_SLICE_START_VALUE 0

//modify following values in special product
#define BRIGHTNESS 4    // -128 ~ 127
#define CONTRAST 0      // -64 ~ 64
#define SATURATION 0    // -64 ~ 128
#define PP_IN_FORMAT_YUV422INTERLAVE            0
#define PP_IN_FORMAT_YUV420SEMI                     1
#define PP_IN_FORMAT_YUV420PLANAR                  2
#define PP_IN_FORMAT_YUV400                             3
#define PP_IN_FORMAT_YUV422SEMI                     4
#define PP_IN_FORMAT_YUV420SEMITIELED           5
#define PP_IN_FORMAT_YUV440SEMI                     6
#define PP_IN_FORMAT_YUV444_SEMI                                 7
#define PP_IN_FORMAT_YUV411_SEMI                                 8

#define PP_OUT_FORMAT_RGB565                    0
#define PP_OUT_FORMAT_ARGB                       1
#define PP_OUT_FORMAT_YUV422INTERLAVE    3
#define PP_OUT_FORMAT_YUV420INTERLAVE    5

typedef struct JpegRegSet {
    struct {
        RK_U32  sw_pp_max_burst     : 5;
        RK_U32  sw_pp_scmd_dis      : 1;
        RK_U32  sw_reserved_1       : 2;
        RK_U32  sw_pp_axi_rd_id     : 8;
        RK_U32  sw_pp_axi_wr_id     : 8;
    } reg0;

    struct {
        RK_U32  sw_color_coeffa1    : 10;
        RK_U32  sw_color_coeffa2    : 10;
        RK_U32  sw_color_coeffb     : 10;
    } reg1;

    struct {
        RK_U32  sw_color_coeffc     : 10;
        RK_U32  sw_color_coeffd     : 10;
        RK_U32  sw_color_coeffe     : 10;
    } reg2;

    struct {
        RK_U32  sw_pp_color_coefff     : 8;
    } reg3;

    struct {
        RK_U32  sw_scale_wratio     : 18;
        RK_U32  sw_hor_scale_mode   : 2;
        RK_U32  sw_ver_scale_mode   : 2;
    } reg4;

    struct {
        RK_U32  sw_scale_hratio    : 18;
    } reg5;

    struct {
        RK_U32  sw_wscale_invra    : 16;
        RK_U32  sw_hscale_invra    : 16;
    } reg6;

    RK_U32 reg7;
    RK_U32 reg8;
    RK_U32 reg9_r_mask;
    RK_U32 reg10_g_mask;
    RK_U32 reg11_b_mask;
    RK_U32 reg12_pp_bot_yin_base;
    RK_U32 reg13_pp_bot_cin_base;

    struct {
        RK_U32  sw_crop_startx      : 9;
        RK_U32  sw_crop_starty_ext  : 3;
        RK_U32  sw_reserved_1       : 4;
        RK_U32  sw_crop_starty      : 8;
        RK_U32  sw_crop_startx_ext  : 3;
        RK_U32  sw_reserved_2       : 1;
        RK_U32  sw_pp_crop8_d_e     : 1;
        RK_U32  sw_pp_crop8_r_e     : 1;
    } reg14;

    struct {
        RK_U32  sw_rangemap_coef_y      : 5;
        RK_U32  sw_ycbcr_range          : 1;
        RK_U32  sw_reserved_1           : 2;
        RK_U32  sw_rangemap_coef_c      : 5;
    } reg15;

    struct {
        RK_U32  sw_rgb_r_padd       : 5;
        RK_U32  sw_reserved_1       : 3;
        RK_U32  sw_rgb_g_padd       : 5;
        RK_U32  sw_reserved_2       : 3;
        RK_U32  sw_rgb_b_padd       : 5;
    } reg16;

    RK_U32 reg17;
    RK_U32 reg18_pp_in_lu_base;
    RK_U32 reg19;
    RK_U32 reg20;
    RK_U32 reg21_pp_out_lu_base;
    RK_U32 reg22_pp_out_ch_base;
    RK_U32 reg23;
    RK_U32 reg24;
    RK_U32 reg25;
    RK_U32 reg26;
    RK_U32 reg27;
    RK_U32 reg28;
    RK_U32 reg29;
    RK_U32 reg30;

    struct {
        RK_U32  sw_contrast_thr1      : 8;
        RK_U32  sw_contrast_thr2      : 8;
    } reg31;

    struct {
        RK_U32  sw_contrast_off1      : 10;
        RK_U32  sw_reserved_1         : 6;
        RK_U32  sw_contrast_off2      : 10;
    } reg32;

    RK_U32 reg33;

    struct {
        RK_U32  sw_pp_in_width      : 9;
        RK_U32  sw_pp_in_w_ext      : 3;
        RK_U32  sw_ext_orig_width   : 9;
        RK_U32  sw_pp_in_height     : 8;
        RK_U32  sw_pp_in_h_ext      : 3;
    } reg34;

    struct {
        RK_U32  sw_pp_out_width      : 11;
        RK_U32  sw_reserved_1      : 5;
        RK_U32  sw_pp_out_height     : 11;
    } reg35;

    struct {
        RK_U32  sw_dither_select_r      : 2;
        RK_U32  sw_dither_select_g      : 2;
        RK_U32  sw_dither_select_b      : 2;
    } reg36;

    struct {
        RK_U32  sw_pp_in_endian     : 1;
        RK_U32  sw_pp_in_a1_endian  : 1;
        RK_U32  sw_pp_in_a2_endsel  : 1;
        RK_U32  sw_pp_out_endian    : 1;
        RK_U32  sw_rgb_pix_in32     : 1;
        RK_U32  sw_reserved_1       : 3;
        RK_U32  sw_pp_in_swap32_e   : 1;
        RK_U32  sw_pp_in_a1_swap32  : 1;
        RK_U32  sw_pp_out_swap16_e  : 1;
        RK_U32  sw_pp_out_swap32_e  : 1;
        RK_U32  sw_reserved_2       : 4;
        RK_U32  sw_pp_in_start_ch   : 1;
        RK_U32  sw_pp_out_start_ch  : 1;
        RK_U32  sw_pp_in_cr_first   : 1;
        RK_U32  sw_pp_out_cr_first  : 1;
        RK_U32  sw_reserved_3       : 4;
        RK_U32  sw_pp_in_struct     : 3;
    } reg37;

    struct {
        RK_U32  sw_rotation_mode      : 3;
        RK_U32  sw_reserved_1         : 5;
        RK_U32  sw_pp_in_format       : 3;
        RK_U32  sw_pp_out_format      : 3;
        RK_U32  sw_reserved_2         : 2;
        RK_U32  sw_pp_in_format_es    : 3;
    } reg38;

    struct {
        RK_U32  sw_display_width      : 12;
    } reg39;

    RK_U32 reg40;

    struct {
        RK_U32  sw_pp_e             : 1;
        RK_U32  sw_deint_blend_e    : 1;
        RK_U32  sw_deint_e          : 1;
        RK_U32  sw_pp_clk_gate_e    : 1;
        RK_U32  sw_pp_pipeline_e    : 1;
        RK_U32  sw_reserved_1       : 3;
        RK_U32  sw_rangemap_y_e     : 1;
        RK_U32  sw_rangemap_c_e     : 1;
        RK_U32  sw_reserved_2       : 6;
        RK_U32  sw_pp_data_disc_e   : 1;
        RK_U32  sw_reserved_3       : 3;
        RK_U32  sw_mask1_e          : 1;
        RK_U32  sw_mask2_e          : 1;
        RK_U32  sw_mask1_ablend_e   : 1;
        RK_U32  sw_mask2_ablend_e   : 1;
        RK_U32  sw_up_cross_e       : 1;
        RK_U32  sw_down_cross_e     : 1;
        RK_U32  sw_left_cross_e     : 1;
        RK_U32  sw_right_cross_e    : 1;
        RK_U32  sw_pp_ahb_hlock_e   : 1;
    } reg41;

    RK_U32   ppReg2[8];
    struct {
        RK_U32  sw_dec_out_tiled_e  : 1;
        RK_U32  sw_dec_latency      : 6;
        RK_U32  sw_pic_fixed_quant  : 1;
        RK_U32  sw_filtering_dis    : 1;
        RK_U32  sw_skip_mode        : 1;
        RK_U32  sw_dec_scmd_dis     : 1;
        RK_U32  sw_dec_adv_pre_dis  : 1;
        RK_U32  sw_priority_mode    : 1;
        RK_U32  sw_refbu2_thr       : 12;
        RK_U32  sw_refbu2_picid     : 5;
        RK_U32  reserve1            : 2;
    } reg50_dec_ctrl;

    struct {
        RK_U32 sw_stream_len       : 24;
        RK_U32  reserve1            : 1;
        RK_U32  sw_init_qp          : 6;
        RK_U32  reserve2           : 1;
    } reg51_stream_info;

    struct {
        RK_U32  sw_startmb_y        : 8;
        RK_U32  sw_startmb_x        : 9;
        RK_U32  sw_apf_threshold    : 14;
        RK_U32  sw_reserve          : 1;
    } reg52_error_concealment;

    RK_U32       reg53_dec_mode;

    struct {
        RK_U32  sw_dec_in_endian    : 1; // #define DEC_RK70_BIG_ENDIAN 0
        RK_U32  sw_dec_out_endian   : 1; // #define DEC_RK70_LITTLE_ENDIAN 1
        RK_U32  sw_dec_inswap32_e   : 1;
        RK_U32  sw_dec_outswap32_e  : 1;
        RK_U32  sw_dec_strswap32_e  : 1;
        RK_U32  sw_dec_strendian_e  : 1;
        RK_U32  reserve3            : 26;
    } reg54_endian;

    struct {
        RK_U32  sw_dec_irq      : 1;
        RK_U32  sw_dec_irq_dis  : 1;
        RK_U32  reserve0        : 2;
        RK_U32  sw_dec_rdy_int  : 1;
        RK_U32  sw_dec_bus_int  : 1;
        RK_U32  sw_dec_buffer_int   : 1;
        RK_U32  reserve1        : 1;
        RK_U32  sw_dec_aso_int  : 1;
        RK_U32  sw_dec_slice_int    : 1;
        RK_U32  sw_dec_pic_inf  : 1;
        RK_U32  reserve2        : 1;
        RK_U32  sw_dec_error_int: 1;
        RK_U32  sw_dec_timeout  : 1;
        RK_U32  reserve3        : 18;
    } reg55_Interrupt;

    struct {
        RK_U32  sw_dec_axi_rn_id    : 8;
        RK_U32  sw_dec_axi_wr_id    : 8;
        RK_U32  sw_dec_max_burst    : 5;
        RK_U32  resever             : 1;
        RK_U32  sw_dec_data_disc_e  : 1;
        RK_U32  resever1            : 9;
    } reg56_axi_ctrl;

    struct {
        RK_U32  sw_dec_e            : 1;
        RK_U32  sw_refbu2_buf_e     : 1;
        RK_U32  sw_dec_out_dis      : 1;
        RK_U32  resever             : 1;
        RK_U32  sw_dec_clk_gate_e   : 1;
        RK_U32  sw_dec_timeout_e    : 1;
        RK_U32  sw_picord_count_e   : 1;
        RK_U32  sw_seq_mbaff_e      : 1;
        RK_U32  sw_reftopfirst_e    : 1;
        RK_U32  sw_ref_topfield_e   : 1;
        RK_U32  sw_write_mvs_e      : 1;
        RK_U32  sw_sorenson_e       : 1;
        RK_U32  sw_fwd_interlace_e  : 1;
        RK_U32  sw_pic_topfield_e   : 1 ;
        RK_U32  sw_pic_inter_e      : 1;
        RK_U32  sw_pic_b_e          : 1;
        RK_U32  sw_pic_fieldmode_e  : 1;
        RK_U32  sw_pic_interlace_e  : 1;
        RK_U32  sw_pjpeg_e          : 1;
        RK_U32  sw_divx3_e          : 1;
        RK_U32  sw_rlc_mode_e       : 1;
        RK_U32  sw_ch_8pix_ileav_e  : 1;
        RK_U32  sw_start_code_e     : 1;
        RK_U32  resever1            : 8;
        RK_U32 sw_dec_ahb_hlock_e  : 1;
    } reg57_enable_ctrl;

    RK_U32                        reg58_soft_rest;

    struct {
        RK_U32  resever             : 2;
        RK_U32  sw_pred_bc_tap_0_2  : 10;
        RK_U32  sw_pred_bc_tap_0_1  : 10;
        RK_U32  sw_pred_bc_tap_0_0  : 10;
    } reg59;

    RK_U32          reg60_addit_ch_st_base;
    RK_U32          reg61_qtable_base;
    RK_U32          reg62_directmv_base;
    RK_U32          reg63_dec_out_base;
    RK_U32          reg64_rlc_vlc_base;

    struct {
        RK_U32  sw_refbu_y_offset   : 9;
        RK_U32  sw_reserve          : 3;
        RK_U32  sw_refbu_fparmod_e  : 1;
        RK_U32  sw_refbu_eval_e     : 1;
        RK_U32  sw_refbu_picid      : 5;
        RK_U32  sw_refbu_thr        : 12;
        RK_U32  sw_refbu_e          : 1;
    } reg65_refpicbuf_ctrl;

    struct {
        RK_U32  build_version   : 3;
        RK_U32  product_IDen    : 1;
        RK_U32  minor_version   : 8;
        RK_U32  major_version   : 4;
        RK_U32  product_numer   : 16;
    } reg66_id;

    struct {
        RK_U32  sw_reserve          : 25;
        RK_U32  sw_dec_rtl_rom      : 1;
        RK_U32  sw_dec_rv_prof      : 2;
        RK_U32  sw_ref_buff2_exist  : 1;
        RK_U32  sw_dec_divx_prof    : 1;
        RK_U32  sw_dec_refbu_ilace  : 1;
        RK_U32  sw_dec_jpeg_exten   : 1;
    } reg67_synthesis_cfg;

    struct {
        RK_U32  sw_refbu_top_sum    : 16;
        RK_U32  sw_refbu_bot_sum    : 16;
    } reg68_sum_of_partitions;

    struct {
        RK_U32  sw_refbu_intra_sum  : 16;
        RK_U32  sw_refbu_hit_sum    : 16;
    } reg69_sum_inf;

    struct {
        RK_U32  sw_refbu_mv_sum : 22;
        RK_U32  sw_reserve      : 10;
    } reg70_sum_mv;

    RK_U32                        reg71_119_reserve[49];

    struct {
        RK_U32  sw_pic_mb_h_ext     : 3;
        RK_U32  sw_pic_mb_w_ext     : 3;
        RK_U32  sw_alt_scan_e       : 1;
        RK_U32  sw_mb_height_off    : 4;
        RK_U32  sw_pic_mb_hight_p   : 8;
        RK_U32  sw_mb_width_off     : 4;
        RK_U32  sw_pic_mb_width     : 9;
    } reg120;

    struct {
        RK_U32  sw_pjpeg_se         : 8;
        RK_U32  sw_pjpeg_ss         : 8;
        RK_U32  sw_pjpeg_al         : 4;
        RK_U32  sw_pjpeg_ah         : 4;
        RK_U32  sw_pjpeg_hdiv8      : 1;
        RK_U32  sw_pjpeg_wdiv8      : 1;
        RK_U32  sw_pjpeg_fildown_e  : 1;
    } reg121;

    struct {
        RK_U32  sw_cb_dc_vlctable3   : 1;
        RK_U32  sw_cr_dc_vlctable3   : 1;
        RK_U32  sw_cb_dc_vlctable    : 1;
        RK_U32  sw_cr_dc_vlctable    : 1;
        RK_U32  sw_cb_ac_vlctable    : 1;
        RK_U32  sw_cr_ac_vlctable    : 1;
        RK_U32  sw_jpeg_stream_all   : 1;
        RK_U32  sw_jpeg_filright_e   : 1;
        RK_U32  sw_jpeg_mode         : 3;
        RK_U32  sw_jpeg_qtables      : 2;
        RK_U32  sw_reserved_1        : 12;
        RK_U32  sw_sync_marker_e     : 1;
        RK_U32  sw_strm_start_bit    : 6;
    } reg122;

    struct {
        RK_U32  sw_pjpeg_rest_freq   : 16;
    } reg123;

    struct {
        RK_U32  sw_stream1_len      : 24;
        RK_U32  sw_coeffs_part_am   : 4;
        RK_U32  sw_resever          : 4;
    } reg124;

    struct {
        RK_U32  resever              : 2;
        RK_U32  sw_pred_bc_tap_5_3   : 10;
        RK_U32  sw_pred_bc_tap_5_2   : 10;
        RK_U32  sw_pred_bc_tap_5_1   : 10;
    } reg125;

    struct {
        RK_U32  resever              : 2;
        RK_U32  sw_pred_bc_tap_6_2   : 10;
        RK_U32  sw_pred_bc_tap_6_1   : 10;
        RK_U32  sw_pred_bc_tap_6_0   : 10;
    } reg126;

    struct {
        RK_U32  resever              : 2;
        RK_U32  sw_pred_bc_tap_7_1   : 10;
        RK_U32  sw_pred_bc_tap_7_0   : 10;
        RK_U32  sw_pred_bc_tap_6_3   : 10;
    } reg127;

    struct {
        RK_U32  sw_pred_tap_6_4     : 2;
        RK_U32  sw_pred_tap_6_M1    : 2;
        RK_U32  sw_pred_tap_4_4     : 2;
        RK_U32  sw_pred_tap_4_M1    : 2;
        RK_U32  sw_pred_tap_2_4     : 2;
        RK_U32  sw_pred_tap_2_M1    : 2;
        RK_U32  sw_pred_bc_tap_7_3  : 10;
        RK_U32  sw_pred_bc_tap_7_2  : 10;
    } reg128;

    struct {
        RK_U32  sw_filt_level_3   : 6;
        RK_U32  sw_filt_level_2   : 6;
        RK_U32  sw_filt_level_1   : 6;
        RK_U32  sw_filt_level_0   : 6;
        RK_U32  resever           : 8;
    } reg129;

    struct {
        RK_U32  sw_quant_1        : 11;
        RK_U32  sw_quant_0        : 11;
        RK_U32  sw_quant_delta_1  : 5;
        RK_U32  sw_quant_delta_0  : 5;
    } reg130;


    RK_U32 reg131_jpg_ch_out_base;

    struct {
        RK_U32  sw_filt_mb_adj_3   : 7;
        RK_U32  sw_filt_mb_adj_2   : 7;
        RK_U32  sw_filt_mb_adj_1   : 7;
        RK_U32  sw_filt_mb_adj_0   : 7;
        RK_U32  sw_filt_sharpness  : 3;
        RK_U32  sw_filt_type       : 1;
    } reg132;


    struct {
        RK_U32  sw_filt_ref_adj_3  : 7;
        RK_U32  sw_filt_ref_adj_2  : 7;
        RK_U32  sw_filt_ref_adj_1  : 7;
        RK_U32  sw_filt_ref_adj_0  : 7;
        RK_U32  sw_resver          : 4;
    } reg133;

    struct {
        RK_U32  sw_ac1_code1_cnt   : 2;
        RK_U32  sw_reserved_1      : 1;
        RK_U32  sw_ac1_code2_cnt   : 3;
        RK_U32  sw_reserved_2      : 1;
        RK_U32  sw_ac1_code3_cnt   : 4;
        RK_U32  sw_ac1_code4_cnt   : 5;
        RK_U32  sw_ac1_code5_cnt   : 6;
        RK_U32  sw_reserved_3      : 2;
        RK_U32  sw_ac1_code6_cnt   : 7;
    } reg134;

    struct {
        RK_U32  sw_ac1_code7_cnt   : 8;
        RK_U32  sw_ac1_code8_cnt   : 8;
        RK_U32  sw_ac1_code9_cnt   : 8;
        RK_U32  sw_ac1_code10_cnt  : 8;
    } reg135;

    struct {
        RK_U32  sw_ac1_code11_cnt   : 8;
        RK_U32  sw_ac1_code12_cnt   : 8;
        RK_U32  sw_ac1_code13_cnt   : 8;
        RK_U32  sw_ac1_code14_cnt   : 8;
    } reg136;

    struct {
        RK_U32  sw_ac1_code15_cnt   : 8;
        RK_U32  sw_ac1_code16_cnt   : 8;
        RK_U32  sw_ac2_code1_cnt    : 2;
        RK_U32  sw_reserved_1       : 1;
        RK_U32  sw_ac2_code2_cnt    : 3;
        RK_U32  sw_reserved_2       : 1;
        RK_U32  sw_ac2_code3_cnt    : 4;
        RK_U32  sw_ac2_code4_cnt    : 5;
    } reg137;

    struct {
        RK_U32  sw_ac2_code5_cnt    : 6;
        RK_U32  sw_reserved_1       : 2;
        RK_U32  sw_ac2_code6_cnt    : 7;
        RK_U32  sw_reserved_2       : 1;
        RK_U32  sw_ac2_code7_cnt    : 8;
        RK_U32  sw_ac2_code8_cnt    : 8;
    } reg138;

    struct {
        RK_U32  sw_ac2_code9_cnt    : 8;
        RK_U32  sw_ac2_code10_cnt   : 8;
        RK_U32  sw_ac2_code11_cnt   : 8;
        RK_U32  sw_ac2_code12_cnt   : 8;
    } reg139;

    struct {
        RK_U32  sw_ac2_code13_cnt   : 8;
        RK_U32  sw_ac2_code14_cnt   : 8;
        RK_U32  sw_ac2_code15_cnt   : 8;
        RK_U32  sw_ac2_code16_cnt   : 8;
    } reg140;

    struct {
        RK_U32  sw_dc1_code1_cnt    : 2;
        RK_U32  sw_reserved_1       : 2;
        RK_U32  sw_dc1_code2_cnt    : 3;
        RK_U32  sw_reserved_2       : 1;
        RK_U32  sw_dc1_code3_cnt    : 4;
        RK_U32  sw_dc1_code4_cnt    : 4;
        RK_U32  sw_dc1_code5_cnt    : 4;
        RK_U32  sw_dc1_code6_cnt    : 4;
        RK_U32  sw_dc1_code7_cnt    : 4;
        RK_U32  sw_dc1_code8_cnt    : 4;
    } reg141;

    struct {
        RK_U32  sw_dc1_code9_cnt     : 4;
        RK_U32  sw_dc1_code10_cnt    : 4;
        RK_U32  sw_dc1_code11_cnt    : 4;
        RK_U32  sw_dc1_code12_cnt    : 4;
        RK_U32  sw_dc1_code13_cnt    : 4;
        RK_U32  sw_dc1_code14_cnt    : 4;
        RK_U32  sw_dc1_code15_cnt    : 4;
        RK_U32  sw_dc1_code16_cnt    : 4;
    } reg142;

    struct {
        RK_U32  sw_dc2_code1_cnt    : 2;
        RK_U32  sw_reserved_1       : 2;
        RK_U32  sw_dc2_code2_cnt    : 3;
        RK_U32  sw_reserved_2       : 1;
        RK_U32  sw_dc2_code3_cnt    : 4;
        RK_U32  sw_dc2_code4_cnt    : 4;
        RK_U32  sw_dc2_code5_cnt    : 4;
        RK_U32  sw_dc2_code6_cnt    : 4;
        RK_U32  sw_dc2_code7_cnt    : 4;
        RK_U32  sw_dc2_code8_cnt    : 4;
    } reg143;

    struct {
        RK_U32  sw_dc2_code9_cnt     : 4;
        RK_U32  sw_dc2_code10_cnt    : 4;
        RK_U32  sw_dc2_code11_cnt    : 4;
        RK_U32  sw_dc2_code12_cnt    : 4;
        RK_U32  sw_dc2_code13_cnt    : 4;
        RK_U32  sw_dc2_code14_cnt    : 4;
        RK_U32  sw_dc2_code15_cnt    : 4;
        RK_U32  sw_dc2_code16_cnt    : 4;
    } reg144;

    RK_U32 reg145_bitpl_ctrl_base;
    RK_U32 reg_dct_strm1_base[2];

    struct {
        RK_U32  sw_slice_h  : 8;
        RK_U32  sw_resver   : 24;
    } reg148;

    RK_U32 reg149_segment_map_base;

    struct {
        RK_U32  sw_dct_start_bit_7   : 6;
        RK_U32  sw_dct_start_bit_6   : 6;
        RK_U32  sw_dct_start_bit_5   : 6;
        RK_U32  sw_dct_start_bit_4   : 6;
        RK_U32  sw_dct_start_bit_3   : 6;
        RK_U32  sw_resver            : 2;
    } reg150;

    struct {
        RK_U32  sw_quant_3        : 11;
        RK_U32  sw_quant_2        : 11;
        RK_U32  sw_quant_delta_3   : 5;
        RK_U32  sw_quant_delta_2   : 5;
    } reg151;

    struct {
        RK_U32  sw_quant_5        : 11;
        RK_U32  sw_quant_4        : 11;
        RK_U32  sw_quant_delta_4   : 5;
        RK_U32  sw_resver         : 5;
    } reg152;

    struct {
        RK_U32  resever              : 2;
        RK_U32  sw_pred_bc_tap_1_1   : 10;
        RK_U32  sw_pred_bc_tap_1_0   : 10;
        RK_U32  sw_pred_bc_tap_0_3   : 10;
    } reg153;

    struct {
        RK_U32  resever              : 2;
        RK_U32  sw_pred_bc_tap_2_0   : 10;
        RK_U32  sw_pred_bc_tap_1_3   : 10;
        RK_U32  sw_pred_bc_tap_1_2   : 10;
    } reg154;

    struct {
        RK_U32  resever              : 2;
        RK_U32  sw_pred_bc_tap_2_3   : 10;
        RK_U32  sw_pred_bc_tap_2_2   : 10;
        RK_U32  sw_pred_bc_tap_2_1   : 10;
    } reg155;

    struct {
        RK_U32  resever              : 2;
        RK_U32  sw_pred_bc_tap_3_2   : 10;
        RK_U32  sw_pred_bc_tap_3_1   : 10;
        RK_U32  sw_pred_bc_tap_3_0   : 10;
    } reg156;

    struct {
        RK_U32  resever              : 2;
        RK_U32  sw_pred_bc_tap_4_1   : 10;
        RK_U32  sw_pred_bc_tap_4_0   : 10;
        RK_U32  sw_pred_bc_tap_3_3   : 10;
    } reg157;

    struct {
        RK_U32  resever              : 2;
        RK_U32  sw_pred_bc_tap_5_0   : 10;
        RK_U32  sw_pred_bc_tap_4_3   : 10;
        RK_U32  sw_pred_bc_tap_4_2   : 10;
    } reg158;
} JpegRegSet;

```