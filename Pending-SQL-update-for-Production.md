### TopCoder Competition Engine - Return Time Infos When Opening Problems

    database informixoltp;

    ALTER TABLE compilation ADD saved_time DECIMAL(14,0);
    ALTER TABLE compilation ADD compiled_time DECIMAL(14,0);