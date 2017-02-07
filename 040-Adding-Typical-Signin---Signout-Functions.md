/src/main/java/{yourpackage}/controller/AppStub.java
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