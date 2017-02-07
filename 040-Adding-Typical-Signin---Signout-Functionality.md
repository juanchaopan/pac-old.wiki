Before you start to add signin/signout functionality, you should design your user-role-authority modules(of course, in PAC Workbench).
Here I create some simple modules and database tables as well: User, Role, Authority, etc.
```sql
set client_encoding=UTF8;

create schema PUBLIC_CRP;
/*id: user
  description: 用戶
  comment: 
 */
create table PUBLIC_CRP.F0301(
    /*用戶ID*/
    USID INT NOT NULL,
    /*密碼*/
    USPSWD VARCHAR(32) NOT NULL,
    /*狀態*/
    USST SMALLINT NOT NULL
);
ALTER TABLE PUBLIC_CRP.F0301 ADD CONSTRAINT USER_PRIMARY PRIMARY KEY (USID);
INSERT INTO PUBLIC_CRP.F0301 (USID,USPSWD,USST) VALUES (8000648,'e10adc3949ba59abbe56e057f20f883e',0);

/*id: role
  description: 角色
  comment: 
 */
create table PUBLIC_CRP.F0310(
    /*角色編碼*/
    RLID VARCHAR(8) NOT NULL,
    /*角色名稱*/
    RLNAME VARCHAR(32) NOT NULL
);
ALTER TABLE PUBLIC_CRP.F0310 ADD CONSTRAINT ROLE_PRIMARY PRIMARY KEY (RLID);
INSERT INTO PUBLIC_CRP.F0310 (RLID,RLNAME) VALUES ('M','Technical Manager');
INSERT INTO PUBLIC_CRP.F0310 (RLID,RLNAME) VALUES ('S','Crew Supervisor');
INSERT INTO PUBLIC_CRP.F0310 (RLID,RLNAME) VALUES ('T','Senior Technician');
INSERT INTO PUBLIC_CRP.F0310 (RLID,RLNAME) VALUES ('0','Technician');

/*id: userrole
  description: 用戶角色
  comment: 
 */
create table PUBLIC_CRP.F0311(
    /*編碼*/
    URID SERIAL NOT NULL,
    /*用戶名*/
    URUSID INT NOT NULL,
    /*角色編碼*/
    URRLID VARCHAR(8) NOT NULL
);
ALTER TABLE PUBLIC_CRP.F0311 ADD CONSTRAINT USERROLE_PRIMARY PRIMARY KEY (URID);
ALTER TABLE PUBLIC_CRP.F0311 ADD CONSTRAINT USERROLE_UNIQUE_0 UNIQUE (URUSID,URRLID);
ALTER TABLE PUBLIC_CRP.F0311 ADD CONSTRAINT USERROLE_REFERENCE_0 FOREIGN KEY (URUSID) REFERENCES PUBLIC_CRP.F0301 (USID);
ALTER TABLE PUBLIC_CRP.F0311 ADD CONSTRAINT USERROLE_REFERENCE_1 FOREIGN KEY (URRLID) REFERENCES PUBLIC_CRP.F0310 (RLID);
INSERT INTO PUBLIC_CRP.F0311 (URUSID,URRLID) VALUES (8000648,'T');
INSERT INTO PUBLIC_CRP.F0311 (URUSID,URRLID) VALUES (8000648,'0');

/*id: authority
  description: 權限
  comment: 
 */
create table PUBLIC_CRP.F0320(
    /*權限編碼*/
    AUID VARCHAR(16) NOT NULL,
    /*權限名稱*/
    AUNAME VARCHAR(32) NOT NULL
);
ALTER TABLE PUBLIC_CRP.F0320 ADD CONSTRAINT AUTHORITY_PRIMARY PRIMARY KEY (AUID);
INSERT INTO PUBLIC_CRP.F0320 (AUID,AUNAME) VALUES ('_MOBILE','移动端登录');
INSERT INTO PUBLIC_CRP.F0320 (AUID,AUNAME) VALUES ('Address_File','Address Attachment Upload');

/*id: roleauthority
  description: 角色權限
  comment: 
 */
create table PUBLIC_CRP.F0321(
    /*編碼*/
    RAID SERIAL NOT NULL,
    /*角色編碼*/
    RARLID VARCHAR(8) NOT NULL,
    /*權限編碼*/
    RAAUID VARCHAR(16) NOT NULL
);
ALTER TABLE PUBLIC_CRP.F0321 ADD CONSTRAINT ROLEAUTHORITY_PRIMARY PRIMARY KEY (RAID);
ALTER TABLE PUBLIC_CRP.F0321 ADD CONSTRAINT ROLEAUTHORITY_UNIQUE_0 UNIQUE (RARLID,RAAUID);
ALTER TABLE PUBLIC_CRP.F0321 ADD CONSTRAINT ROLEAUTHORITY_REFERENCE_0 FOREIGN KEY (RAAUID) REFERENCES PUBLIC_CRP.F0320 (AUID);
ALTER TABLE PUBLIC_CRP.F0321 ADD CONSTRAINT ROLEAUTHORITY_REFERENCE_1 FOREIGN KEY (RARLID) REFERENCES PUBLIC_CRP.F0310 (RLID);
INSERT INTO PUBLIC_CRP.F0321 (RARLID,RAAUID) VALUES ('M','_MOBILE');
INSERT INTO PUBLIC_CRP.F0321 (RARLID,RAAUID) VALUES ('S','_MOBILE');
INSERT INTO PUBLIC_CRP.F0321 (RARLID,RAAUID) VALUES ('T','_MOBILE');
INSERT INTO PUBLIC_CRP.F0321 (RARLID,RAAUID) VALUES ('0','_MOBILE');
INSERT INTO PUBLIC_CRP.F0321 (RARLID,RAAUID) VALUES ('T','Address_File');
```

The signin/signout Controller will be like this:
AppController.java
```java
package com.kerryprops.mp.server.controller;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.kerryprops.mp.server.FilterLogicExpr;
import com.kerryprops.mp.server.bean.Roleauthority;
import com.kerryprops.mp.server.bean.User;
import com.kerryprops.mp.server.bean.Userrole;
import com.kerryprops.mp.server.mapper.mp.RoleauthorityMapper;
import com.kerryprops.mp.server.mapper.mp.UserMapper;
import com.kerryprops.mp.server.mask.UserMask;
import org.apache.commons.codec.digest.DigestUtils;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

/**
 * Created by Administrator on 2/4/2017.
 */
@RestController
@RequestMapping(value = "api/app/", produces = "application/json;charset=UTF-8")
public class AppController {
    @RequestMapping("signin/")
    public void signin(HttpSession session, HttpServletRequest request, HttpServletResponse response, @RequestParam Integer usid, @RequestParam String uspswd) throws JsonProcessingException {
        User u = userMapper.get(usid, new UserMask().setUsid(true).setUspswd(true));
        if (u == null || !u.getUspswd().equals(DigestUtils.md5Hex(uspswd)) ||
                roleauthorityMapper.count(
                        new FilterLogicExpr().equalsString(Roleauthority.FIELD_RAAUID, "_MOBILE").existsObject(
                                Userrole.TABLE, new FilterLogicExpr().equalsField(Userrole.FIELD_URRLID, Roleauthority.FIELD_RARLID).equalsNumber(Userrole.FIELD_URUSID, usid)).toString()) == 0) {
            response.setStatus(HttpServletResponse.SC_FORBIDDEN);
            return;
        }
        session.setAttribute("usid", u.getUsid());
        response.setStatus(HttpServletResponse.SC_OK);
    }

    @RequestMapping("signout/")
    public void signout(HttpSession session, HttpServletRequest request, HttpServletResponse response) {
        if (session.getAttribute("usid") == null) {
            response.setStatus(HttpServletResponse.SC_NO_CONTENT);
            return;
        }
        session.removeAttribute("user");
        response.setStatus(HttpServletResponse.SC_OK);
    }

    @Value(value = "#{roleauthorityMapper}")
    private RoleauthorityMapper roleauthorityMapper;
    @Value(value = "#{userMapper}")
    private UserMapper userMapper;
    @Value(value = "#{jackson}")
    private ObjectMapper jackson;

}
```
The signin/signout Stub will be like this:
AppStub.java
```java
package com.kerryprops.mp.gen.stub;

import android.content.Context;

import com.kerryprops.mp.gen.RetrofitFactory;

import io.reactivex.Flowable;
import io.reactivex.schedulers.Schedulers;
import retrofit2.Response;
import retrofit2.http.GET;
import retrofit2.http.Query;

/**
 * Created by Administrator on 2/4/2017.
 */

public class AppStub {
    private static AppStub service;
    private Api api;

    public AppStub(Context context) {
        api = RetrofitFactory.getInstance(context).create(Api.class);
    }

    public static AppStub getInstance(Context context) {
        if (service == null) {
            service = new AppStub(context);
        }
        return service;
    }

    public Flowable<Response<Void>> signin(Integer usid, String uspswd) {
        return api.signin(usid, uspswd).subscribeOn(Schedulers.io());
    }

    public Flowable<Response<Void>> signout() {
        return api.signout().subscribeOn(Schedulers.io());
    }

    public interface Api {
        @GET("api/app/signin/")
        Flowable<Response<Void>> signin(@Query("usid") Integer usid, @Query("uspswd") String uspswd);

        @GET("api/app/signout/")
        Flowable<Response<Void>> signout();
    }
}
```